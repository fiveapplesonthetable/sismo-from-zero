# Chapter 18 — The Linux fix: a reviewer's guide

*Prerequisite: [Chapter 5 — eBPF from zero](05-ebpf-from-zero.md), [Chapter 10 — The Linux CPU profiler I: the BPF programs](10-bpf-programs.md), [Chapter 11 — The Linux CPU profiler II: the Zig loader](11-bpf-loader-zig.md). The previous seventeen chapters explained how sismo is *supposed* to work. This one is the honest part: the BPF in `sched.bpf.c` did not load at all on a stock Linux 6.8 kernel, and once coerced into loading it recorded almost nothing — and this chapter walks the real fix we landed, the three verifier rejections behind it, the design decisions a reviewer will question, and the red herrings that cost us a reboot.*

This chapter is grounded in a real commit on the sismo fork: **`9b4db31`** on `fiveapplesonthetable/sismo`, branch `fix-linux-bpf-cpu-profiler`, titled *"Fix Linux BPF CPU profiler: load on 6.8+ verifier, profile target subtree."* Every snippet below is the post-fix tree at `src/c/sismo_bpf/`; where a line was *added* by the fix, the prose says so.

---

## 18.1 The change, in one paragraph

Recall the symptom a user hits. On Linux, `sismo record -- ./app` builds a counting PMU group, attaches the two BPF programs from [Chapter 10](10-bpf-programs.md) — `on_sched_switch` (a `tp_btf/sched_switch` program) and `on_tick` (a `perf_event` sampler) — and drains their ring buffer from a worker thread ([Chapter 11](11-bpf-loader-zig.md)). On kernel 6.8 that attach never happened. The loader's `bpf_object__load` returned non-zero, surfaced in Zig as `error.BpfLoad` (`linux_bpf_capture.zig:504`), and `cmd_record` printed the giveaway line:

```zig
// src/cmd_record.zig:1410
std.debug.print("sismo record: bpf capture init failed: {s} — CPU samples disabled\n", .{@errorName(err)});
```

CPU samples disabled — sismo fell back to a *sched-only* trace, with `sched_slice` rows but no `perf_sample` rows, no flamegraph. And even once we got it to load, it sampled only the *exact pid* sismo launched, so any workload that forks — a server, a worker pool, even `timeout cmd` — recorded roughly **zero** CPU samples, because the real work lived in child processes the filter rejected.

The **fix** is small and entirely kernel-side: two files, **52 insertions and 14 deletions**. One line in `kernel_defs.h` (a new field on the CO-RE `task_struct`), the rest in `sched.bpf.c`. There is **no behavior change in userspace** — the Zig loader, the proto encoders, the build system are all untouched. That is the first claim a reviewer should verify:

- `src/c/sismo_bpf/kernel_defs.h` — add `real_parent` to the relocated `task_struct` (1 line).
- `src/c/sismo_bpf/sched.bpf.c` — zero-init two stack structs, mask two loop indices, add the subtree walk, move the target filter (51 added / 14 removed).

Three problems hide in those 52 lines. Two are **verifier** problems — the program is *correct* but the kernel's static analyzer can't prove it (Chapter 5: the verifier rejects what it can't prove, not only what's wrong). One is *semantic* — the program was provably safe and provably profiling the wrong thing. We take them in that order.

---

## 18.2 The three rejections, with the real verifier messages

### (a) The uninitialized struct: `R9 !read_ok`

Both programs open the same way: read every PMU counter slot on this CPU, diff it against the previous reading, credit the delta to a thread. The diffing lives in `read_advance`, which has an early return:

```c
// src/c/sismo_bpf/sched.bpf.c:185
static __always_inline void read_advance(struct sismo_counters *dc) {
  __u32 zero = 0;
  __u32 cpu = bpf_get_smp_processor_id();
  struct sismo_last *last = bpf_map_lookup_elem(&last_pe, &zero);
  if (!last)
    return;           // <-- returns WITHOUT writing *dc
```

The naïve design — what was there before the fix — is exactly what you'd write in ordinary C: `struct sismo_counters dc;` then `read_advance(&dc); credit(prev, &dc);`. You and I know `last_pe` is a one-entry array map that can never be absent, so the early return never fires and `dc` is always filled. The verifier does not know that. Every `bpf_map_lookup_elem` returns a **verifier-nullable** pointer — the analyzer is *required* to walk the null branch, because a real lookup *can* return null (a hash miss, a too-large index). On that branch `read_advance` returns leaving `dc` untouched; then `credit` reads `dc->v[s]`. The verifier has tracked that those slots were never written, and rejects the load:

```
; credit(prev, &dc)
R9 !read_ok
```

`R9 !read_ok` means: *register R9 points at a stack slot you are reading before you wrote it.* It is one of the verifier's bedrock rules from Chapter 5 — **no reads of uninitialized memory** — and on a real path it would stop a genuine info leak (uninitialized kernel stack bytes flowing into a map). Here the path is dead, but "dead" is a runtime fact and the verifier reasons at load time.

The fix makes the dead path harmless by construction:

```c
// src/c/sismo_bpf/sched.bpf.c:240   (and :258 for on_tick)
struct sismo_counters dc = {};
read_advance(&dc);
```

`= {}` zero-initializes the whole struct before `read_advance` is even called. Now both branches of the lookup leave `dc` fully defined, the read is provably OK, and the cost is one `memset` of a stack struct on the context-switch path. The fix touches both programs because both open with the same `read_advance` / `credit` pair (`on_sched_switch` at :240, `on_tick` at :258).

> **The one rule for BPF stack structs.** Every `bpf_map_lookup_elem` is nullable to the verifier, and any helper with an early-return-on-null leaves its out-params undefined on that branch. If a struct's address crosses into such a helper, zero-init it at declaration. `= {}` is the price of a load-time proof over a runtime invariant the verifier can't see.

### (b) The kernel-stack loop the verifier couldn't bound: `off=768`

`on_tick` captures the interrupted kernel stack into a per-CPU scratch map, then resolves each address to a symbol id. `bpf_get_stack` returns a byte count; dividing by 8 gives `nr_kernel`, capped at `SISMO_MAX_KERNEL_STACK` (`64`, `sismo_bpf.h:18`). The resolve loop:

```c
// src/c/sismo_bpf/sched.bpf.c:290
for (int i = 0; i < SISMO_MAX_KERNEL_STACK && i < nr_kernel; i++) {
  __u32 j = (__u32)i & (SISMO_MAX_KERNEL_STACK - 1);
  barrier_var(j);  // stop clang folding j back to i + strength-reducing
  ks->id[j] = resolve_ksym(ks->addr[j]);
}
```

The naïve pre-fix loop was the obvious one: `for (i = 0; i < 64 && i < nr_kernel; i++) ks->id[i] = resolve_ksym(ks->addr[i]);`. `ks->id` is a `__u32[64]` inside a map value of `768` bytes (`64 × 8 addresses + 64 × 4 ids = 512 + 256`). The index `i` is bounded by the literal `64` right there in the condition — *obviously* in range. The verifier rejected it anyway:

```
invalid access to map value, value_size=768 off=768 size=4
```

The subtlety is in the `&&`. The condition is `i < 64 && i < nr_kernel`. `nr_kernel` derives from a helper return, so its upper bound is the verifier's worst case, not `64`; walking the path bounded by that second clause, the analyzer **loses** the tight `i < 64` bound from the first. It now believes `i` can reach the end of the map value, so `ks->id[i]` overruns by one — hence `off=768` (a write *at* offset 768, exactly `value_size`, one past the end).

The program is correct; the verifier's range tracking is conservative. The fix forces the bound back to a constant by **masking the index**: `j = i & (64 - 1)` is, by the algebra of bitmasks, always in `[0, 63]` whatever the verifier believes about `i`. This is **derived, not decreed** — `& (N-1)` is `& 63` *because* `SISMO_MAX_KERNEL_STACK` is a power of two, and `x & (2^k - 1)` is exactly `x mod 2^k`, a range the verifier proves trivially.

`barrier_var(j)` is the second, subtler move. Without it clang notes that inside the loop `i < 64` is already proven, so `j == i`, "optimizes" the mask away, and feeds plain `i` back to the array — handing the verifier the exact expression it couldn't bound, and the rejection returns. `barrier_var` makes `j` opaque to the optimizer so the masked index survives into the emitted bytecode. The same pattern repeats where the ids are copied into the shipped record (`sched.bpf.c:317`).

> **Note.** This loop is a *real* bounded loop, not `#pragma unroll`. The comment at `:286` explains why: `resolve_ksym` inlines a ringbuf reserve plus a `bpf_snprintf`, so 64 unrolled copies would blow the 512-byte BPF stack. The kernel verifier has supported bounded loops (following backward branches) since 5.3; the masking is what makes *this* bounded loop's accesses provable, not the loop form itself.

### (c) Profiling the subtree, not the pid

The third problem isn't a verifier fight — the pre-fix program loaded fine on this axis and ran exactly as written. It just profiled the wrong process. Both programs filtered like this:

```c
// pre-fix on_tick
__u32 tgid = BPF_CORE_READ(cur, tgid);
if (tgt != 0 && tgid != tgt)   // exact-pid match only
  return 0;
```

The obvious question: what's wrong with "only sample the process I launched"? On Linux sismo *must spawn* its target — there is no `--pid` attach ([Chapter 13](13-cross-platform.md), [Chapter 19](19-capture-it-yourself.md)) — and almost every interesting workload immediately forks: a server spawns a worker pool, a tool re-execs, even `timeout cmd` puts your program in a child. The CPU work lives in those children, whose `tgid != tgt`, so the filter discards every sample. The trace comes back busy on the scheduler timeline and empty on the flamegraph.

This is exactly what `perf record`'s `inherit` flag fixes — a profiled event is inherited by children so the whole process tree is captured. sismo's equivalent is a bounded walk up the parent chain, added by the fix:

```c
// src/c/sismo_bpf/sched.bpf.c:158   (new function)
static __always_inline bool task_in_target_tree(struct task_struct *task,
                                                __u32 tgt) {
#pragma unroll
  for (int i = 0; i < 24; i++) {
    if (!task) break;
    if ((__u32)BPF_CORE_READ(task, tgid) == tgt)
      return 1;
    struct task_struct *parent = BPF_CORE_READ(task, real_parent);
    if (parent == task) break;  // pid 1 is its own real_parent
    task = parent;
  }
  return 0;
}
```

Read it back: start at the sampled task and walk `real_parent` up to 24 levels. If any ancestor's `tgid` equals the target, this task is in the subtree — sample it. The walk terminates on a null link or on reaching pid 1, which is its own `real_parent` (without that guard the loop would spin on pid 1 to the unroll limit). Reading `real_parent` is what required the one-line `kernel_defs.h` change: the field had to be added to the **CO-RE** `task_struct` stub so `BPF_CORE_READ` can relocate its offset against the running kernel's BTF (Chapter 5). `#pragma unroll` over a fixed 24 is fine — the body is small, no ringbuf reserve, so unrolling doesn't threaten the 512-byte BPF stack.

The filter in `on_tick` then becomes a subtree test instead of an equality:

```c
// src/c/sismo_bpf/sched.bpf.c:266
if (tgt != 0 && !task_in_target_tree(cur, tgt))
  return 0;
```

And `on_sched_switch` drops its filter *entirely* — it now credits every thread's counter delta unconditionally (`sched.bpf.c:249`). That asymmetry is deliberate, and it's the first thing 18.3 explains.

---

## 18.3 Design decisions a reviewer will question

**Why does `on_sched_switch` credit *all* threads while `on_tick` filters?** After the fix, the subtree filter lives *only* at emission; the per-switch path credits unconditionally (`sched.bpf.c:243`). The reason is a timing bug you only see in the forking case. `credit` accumulates each thread's counter delta into its own task-storage, so when a sample finally fires the thread already has accurate cumulative counters. If `on_sched_switch` *also* filtered to the subtree, a just-forked worker would accumulate nothing until the filter first recognized it — and its first sample would carry a garbage delta (the whole interval since the counters were parked, not since it started running). Crediting unconditionally means a freshly-forked worker has correct counters the instant it's first sampled. The cost is cheap task-storage adds on threads we'll never emit.

**Why a parent-walk, not fork-tracking?** `perf`'s approach is *event inheritance*: hook `fork`, clone the event onto each child at birth. We instead resolve membership lazily at sample time by walking `real_parent`. The walk is simpler (no fork hook, no per-child event lifecycle, no map of live children) and stateless. Its honest cost is in 18.4.

**Why cap the walk at 24?** A deeper chain isn't recognized — but it would have had to fork 24 times beneath the target, far beyond any realistic depth. The lesson generalizes: pick the smallest bound that never bites real data, because every loop in BPF is something the verifier will hold you to.

---

## 18.4 The red herrings

Two wrong turns, recorded honestly so the next person skips them.

**Lockdown is not the problem — but it looks exactly like it.** When the verifier rejects a program, `BPF_PROG_LOAD` fails with **`EACCES`** — *Permission denied* — surfaced verbatim as "BPF program load failed: Permission denied." On a Secure-Boot machine with kernel **lockdown** active, BPF loads *also* fail with a permission-shaped error, and lockdown is a famous real cause of "my eBPF won't load." So the natural diagnosis is lockdown — and we chased it, including a Secure-Boot-off reboot, which **did not help**, because the program was never lockdown's problem: it was `R9 !read_ok` and `off=768`. The tell is in the log. A *policy* failure gives a one-line `EACCES` with no program analysis; a *verifier* rejection gives `EACCES` **plus a disassembly with the offending instruction and register state**. If you see register names, it's the verifier. Read the full log before blaming lockdown or `perf_event_paranoid`.

**Misreading the pid.** The empty-flamegraph symptom briefly looked like the filter was comparing a *namespace* pid against a global one — which would also "match nothing." It wasn't: sismo runs in the init pid namespace and the comparison was global on both sides. The real cause was the forking semantics of 18.2(c). The lesson: when a filter matches nothing, prove *what value each side holds* before theorizing about namespaces.

One honest nuance that is *not* a red herring but a real limitation: a parent-walk and `perf`'s event-inheritance **disagree on reparented grandchildren**. If a target's child dies and the grandchild is reparented (to a subreaper or pid 1), its live `real_parent` chain no longer passes through the target, so the subtree walk drops it — whereas `perf`'s event, attached at fork, keeps following it. For a short `sismo record` of a normal workload this never bites; for a daemon that orphans long-lived workers it would. We chose the simpler mechanism with eyes open.

---

## 18.5 How to review a BPF change (and verify this one)

The method, distilled from the three rejections:

1. **Read the verifier log, not the errno.** The errno is always `EACCES`; the log tells you *why*. `!read_ok` is an uninitialized read (init it). `invalid access to map value off=N` is a bounds-proof failure (mask the index; check `off` against `value_size`). `back-edge` is an unbounded loop (add a literal cap). Register state points at the value the verifier lost track of.
2. **Reproduce the load in isolation.** Build the BPF object (`zig build` runs `clang -target bpf`, [Chapter 16](16-the-build-system.md)) and load it as root with `perf_event_paranoid=-1`. If it loads, the verifier is satisfied; everything past that is semantics.
3. **Audit init-and-bound on every map access.** Is each looked-up struct zero-initialized at declaration? Is each map-value index masked to a provable range, with a `barrier_var` so clang keeps the mask?
4. **Check the filter against the workload shape.** Process *tree* or just pid? Run it against a forking target and confirm non-zero samples.

The verification that landed with this fix: on **Linux 6.8.0-117 (x86_64)**, profiling a `trace_processor` pool daemon now captures both the server *and* its forked workers — **~68k samples across both** — where the pre-fix build recorded zero. That is the same trace [Chapter 17 — One sample, end to end](17-one-sample-end-to-end.md) traces a single sample through; this fix is *why that trace has samples at all*.

---

## 18.6 A probe checklist

Before approving a BPF change to sismo, confirm:

- [ ] **It loads on the target kernel.** Build, load as root, read the *full* verifier log on failure — register state means verifier, bare `EACCES` means policy (lockdown / paranoid).
- [ ] **Every map-lookup out-param is zero-initialized at declaration** (`= {}`), so the verifier-nullable null branch can't leave it `!read_ok`.
- [ ] **Every map-value array index is masked** to a power-of-two bound (`i & (N-1)`) and **`barrier_var`'d** so clang can't fold the mask away.
- [ ] **Every loop has a literal cap** the verifier can see, and bodies with ringbuf/`snprintf` inlined are real loops, not `#pragma unroll`.
- [ ] **The filter matches the workload's process tree**, not just the launched pid — test against a forking target and assert non-zero `perf_sample` rows.
- [ ] **CO-RE fields you read are declared** in `kernel_defs.h` with `preserve_access_index` (a new field read without a stub declaration won't compile).
- [ ] **The hot path stays cheap** — per-switch crediting is unconditional and allocation-free; expensive work (stack capture, symbol interning) lives only in the sampling path.

---

## 18.7 What you now know

- The Linux CPU profiler shipped **broken on kernel 6.8** — the BPF wouldn't load, and once loaded it sampled only the exact launched pid — and the fix is **52 lines across two kernel-side files**, with no userspace change.
- The **verifier** rejects correct-but-unprovable code: an early-return helper leaving a struct `!read_ok` (fixed by `= {}`), and a loop index whose tight bound is lost through an `&&`, flagged as a map-value overrun `off=768` (fixed by masking `i & (N-1)` plus `barrier_var` so clang keeps the mask).
- Profiling a *forking* workload needs **subtree membership**, not pid equality: a bounded **`real_parent` walk** (`task_in_target_tree`) matching `perf record`'s **inherit**, with per-switch credit moved off the filter so freshly-forked workers carry accurate counters.
- A verifier and a **lockdown** rejection both surface as `EACCES`; the **verifier log's register state** tells them apart — and the parent-walk's honest limit is reparented grandchildren.

You can now read, modify, and *review* sismo's kernel code line by line — the whole point of the book. The last open question is the simplest: how do you run all of this yourself and see a flamegraph come out?

[« Chapter 17 — One sample, end to end](17-one-sample-end-to-end.md)  ·  [Chapter 19 — Capture a profile yourself »](19-capture-it-yourself.md)
