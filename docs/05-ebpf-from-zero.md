# Chapter 5 — eBPF from zero

*Prerequisite: [Chapter 3](03-perf-event-open.md) (helps: [Chapter 4](04-skid-and-pebs.md)). Chapter 3 gave you a perf event that overflows and writes records into an mmap ring; that's the kernel handing you raw data and getting out of the way. This chapter is about the opposite deal: shipping a small program **into** the kernel so it runs at the overflow — reads the counter, walks the stack, interns the symbols — and only then hands you the result. The mechanism is **eBPF**, the gate it must pass through is the **verifier**, and the central tension is that the kernel will run almost-arbitrary code in its own address space only because it has first proved, statically, that the code cannot misbehave.*

All sismo citations are against the tree at `/home/zim/dev/sismo-test/sismo`; the kernel-side program lives at `src/c/sismo_bpf/sched.bpf.c`, its loader at `src/linux_bpf_capture.zig`, and the build glue in `build.zig`.

---

## 5.1 Why put code in the kernel at all

Recall the shape of Chapter 3's loop: the kernel writes a sample into a ring buffer, userspace wakes up, reads `IP / tid / time / callchain`, and does something with it. That works. So the obvious question is — why complicate it? Why ship a *program* into the kernel instead of just draining records?

Imagine the naïve "just drain records" design for what sismo actually wants, which is **per-thread PMU accounting plus stacks**. Three things break:

1. **You can't aggregate in the kernel.** sismo wants to credit each thread's cycle delta to that thread's running total. With raw records, every counter read crosses into userspace, gets matched to a tid, and gets summed there — a syscall and a context switch per event, at sampling rates of thousands per second per CPU.
2. **You can't make a *decision* at the hook.** sismo only wants samples from the target process and its descendants (the workers it forks). The kernel can't know that policy; with raw records, every CPU on the machine ships every sample and userspace filters — paying for data it throws away.
3. **You can't enrich at the source.** sismo resolves each kernel address to a symbol *in the kernel* (so the raw address, and with it the KASLR slide, never leaves — `sched.bpf.c:113-117`). Raw records can't do that; they'd ship addresses and symbolize offline, leaking layout.

**eBPF** ("extended Berkeley Packet Filter," though it long outgrew packets) is the answer to all three. It is a way to load a small program *into the running kernel* that executes at a hook you choose — a tracepoint, a timer overflow, a function entry — with access to a curated set of **helpers** and to **maps** (kernel-resident data structures) it shares with userspace. It is, in Brendan Gregg's framing, a custom kernel sensor you install without recompiling or rebooting. sismo's entire Linux CPU profiler is one such program — 327 lines of restricted C — and the rest of this chapter is how those lines get safely into the kernel.

> The litmus test for this chapter: when you finish, the `perf_event_open(2)` man page's `precise_ip` notes and the eBPF Docs "Verifier" page should read like commentary on code you've already seen, not new material.

---

## 5.2 The pipeline: restricted C → bytecode → verifier → JIT

Here is the obvious next question: if it's "a program," what language, and how does it get in? The answer is a four-stage pipeline, and sismo's build walks every stage.

```
┌──────────────┐  clang -target bpf   ┌────────────┐
│ sched.bpf.c  │ ───────────────────► │ sched.bpf.o│  (ELF: BPF bytecode
│ restricted C │   -O2 -g (BTF)       │  bytecode  │   + BTF + .maps + CO-RE
└──────────────┘                      └─────┬──────┘    relocations)
                                            │ @embedFile → baked into sismo
                                            ▼
   userspace (linux_bpf_capture.zig)  ┌───────────────┐
   bpf_object__open_mem(bytes)        │    libbpf     │  parse ELF, create maps,
   bpf_object__load(obj) ───────────► │  (loader)     │  apply CO-RE relocations
                                      └──────┬────────┘
                                             │ bpf(BPF_PROG_LOAD) syscall
                                             ▼
                                      ┌───────────────┐
                                      │  THE VERIFIER │  proves safety on every
                                      │  (in kernel)  │  path — or rejects (§5.3)
                                      └──────┬────────┘
                                             │ accepted
                                             ▼
                                      ┌───────────────┐
                                      │      JIT       │  BPF bytecode → native
                                      │ (in kernel)    │  machine code; attach
                                      └───────────────┘  to hook; runs at events
```

You do not write BPF bytecode by hand. You write **restricted C** — a C dialect with no unbounded loops, no arbitrary calls, no floating point, a 512-byte stack — and Clang's BPF backend compiles it to BPF bytecode, an ELF object carrying the code, the map definitions, and type metadata. sismo's build does exactly this, as a single command in the build graph:

```zig
// build.zig:295
const bpf_compile = b.addSystemCommand(&.{ "clang", "-target", "bpf", "-D__TARGET_ARCH_x86", bpf_inc, "-Wno-missing-declarations", "-O2", "-g", "-c" });
bpf_compile.addFileArg(b.path("src/c/sismo_bpf/sched.bpf.c"));
```

`-target bpf` selects the BPF backend; `-g` is not optional — it emits **BTF** (BPF Type Format, §5.6), the type metadata the verifier and CO-RE depend on. The output `sched.bpf.o` is then baked straight into the sismo binary so there is no `.o` to ship or find at runtime:

```zig
// build.zig:298
const bpf_o = bpf_compile.addOutputFileArg("sched.bpf.o");
sismo_mod.addAnonymousImport("sched.bpf.o", .{ .root_source_file = bpf_o });
```

`addAnonymousImport` makes the compiled object available to Zig as if it were a module, and the loader pulls its bytes in with `@embedFile` — a comptime read of a file into a `[]const u8`:

```zig
// src/linux_bpf_capture.zig:297
const bpf_obj_bytes = @embedFile("sched.bpf.o");
```

So `sched.bpf.o` is a slice of bytes inside the `sismo` executable. At runtime, the loader hands those bytes to **libbpf** — the userspace loader library — which parses the ELF, creates the maps, applies CO-RE relocations, and issues the `bpf(BPF_PROG_LOAD, …)` syscall that submits the bytecode to the verifier:

```zig
// src/linux_bpf_capture.zig:501
const obj = c.bpf_object__open_mem(bpf_obj_bytes.ptr, bpf_obj_bytes.len, null) orelse
    return error.BpfOpen;
errdefer c.bpf_object__close(obj);
if (c.bpf_object__load(obj) != 0) return error.BpfLoad;
```

`bpf_object__open_mem` parses the embedded ELF; `bpf_object__load` is where the bytes meet the verifier. If the verifier rejects the program, `bpf_object__load` returns nonzero and sismo gets `error.BpfLoad` — and somewhere on the host's kernel log is a multi-page rejection transcript. Chapter 18 reproduces three real ones. The next section is why they exist.

---

## 5.3 The verifier, in depth

This is the heart of eBPF, and the part most worth your patience: before the JIT touches a single instruction, **the verifier** statically analyzes the program along *every* reachable path and proves it cannot harm the kernel. If it cannot prove safety, it refuses to load — there is no runtime fallback, no sandbox catching a fault later. The program runs in the kernel's own address space at native speed precisely because the proof was done up front.

The naïve mental model — "the kernel checks pointers at runtime, like a safe language" — is wrong, and the difference is the whole point. There is no runtime check. The verifier walks the control-flow graph as an abstract interpreter, tracking, for *every register at every instruction*, a type and a value range. A pointer into a map value carries the map's value size; a scalar carries its known min/max. An access is allowed only if the abstract state *proves* it in-bounds for all paths that reach it. Four properties it enforces, each of which leaves a visible fingerprint in `sched.bpf.c`:

**1. Bounded loops — it must prove termination.** Early BPF banned loops entirely; since kernel 5.3 the verifier can follow backward branches, but only if it can bound the iteration count. sismo's kernel-stack resolve loop is a *real* loop (not unrolled), bounded by two constants and a runtime count:

```c
// src/c/sismo_bpf/sched.bpf.c:290
for (int i = 0; i < SISMO_MAX_KERNEL_STACK && i < nr_kernel; i++) {
  __u32 j = (__u32)i & (SISMO_MAX_KERNEL_STACK - 1);
  barrier_var(j);  // stop clang folding j back to i + strength-reducing
  ks->id[j] = resolve_ksym(ks->addr[j]);
}
```

`SISMO_MAX_KERNEL_STACK` is 64 (`sismo_bpf.h:18`), a compile-time bound, so the loop provably terminates. But notice the index isn't `i` — it's `j = i & (64 - 1)`, a **bitmask**. That is property 3 showing up; we'll come back to it.

**2. No uninitialized reads.** The verifier tracks which stack slots have been written and rejects any read of a slot it hasn't seen initialized. This caught sismo on kernel 6.8. `read_advance` early-returns if a map lookup is null (`sched.bpf.c:188-190`) without writing its output struct `dc`; the caller then reads `dc`. The verifier sees a path where `dc` is read unwritten and rejects it with `R9 !read_ok`. The fix is one token — zero-initialize at the declaration:

```c
// src/c/sismo_bpf/sched.bpf.c:240
struct sismo_counters dc = {};
read_advance(&dc);
```

`= {}` writes every byte, so on *every* path `dc` is initialized before the read. (`on_tick` carries the identical fix at `sched.bpf.c:258`, with a comment naming the exact verifier message — these are scar tissue, not decoration.)

**3. Every memory access provably in-bounds.** This is why the loop index is masked. The verifier knows the loop runs while `i < 64`, but through the conjunction `i < SISMO_MAX_KERNEL_STACK && i < nr_kernel` it *loses track* of the `i < 64` bound — `nr_kernel` is a runtime value, and the verifier's range analysis can't carry the constant bound across that compound condition. So an access `ks->id[i]` looks, to the verifier, like it might run off the end of the map value (`invalid access to map value off=...`). Masking `j = i & (N-1)` makes the bound *syntactic*: for any `i`, `j` is provably in `[0, N)`, because `N` is a power of two and the mask keeps only the low bits. The `barrier_var(j)` exists because Clang, seeing `j == i` along the in-bounds path, would happily fold `j` back to `i` and undo the proof; the barrier forces it to treat `j` as opaque. Two lines of defensive coding, both load-bearing, both there to satisfy a *static* proof.

**4. No leaking kernel pointers, and type discipline.** The verifier tracks pointer *types* — a context pointer, a map-value pointer, a stack pointer, a scalar are all distinct, and you cannot, say, return a raw kernel pointer to userspace or do arbitrary arithmetic that would forge one. This is why sismo resolves kernel symbols in-kernel and ships only an opaque interned `id` (`sched.bpf.c:113-117`): the kernel address is a verified map key and a `%pB` lookup argument, never a value that crosses to userspace.

> **The one rule of writing BPF:** the verifier is a theorem prover, not a linter, and it does not trust you. Anything it cannot *prove* safe along every path it rejects — even when you can see the access is fine. You write to make the proof go through: bound your loops with constants, initialize before you read, mask your indices, and read the rejection log as the proof obligation it is. Chapter 18 is this rule applied to a real fix.

A consequence worth internalizing now, because it bites in Chapter 18: a verifier rejection surfaces as `EACCES` from the `bpf()` syscall — the *same* errno the kernel returns when a security policy (lockdown, `perf_event_paranoid`) forbids the load. "Permission denied" can mean "the proof failed," and the only way to tell them apart is to read the verifier log.

---

## 5.4 Maps: how a BPF program remembers and shares

A BPF program at a hook is, by itself, amnesiac — it runs, returns, and forgets. The obvious question: where does state live between invocations, and how does userspace see it? The answer is **maps** — typed, kernel-resident data structures, created by libbpf at load, referenced by the program by name, and (for most types) readable from userspace by file descriptor. sismo declares seven, and the *choice of map type* is a design statement each time. Here is the menu, read off sismo's own declarations:

| Map type | sismo map | Why this type |
|---|---|---|
| `PERF_EVENT_ARRAY` | `counters_pe` (`sched.bpf.c:48`) | holds the userspace-opened PMU **perf event** fds, indexed `slot*MAX_CPUS+cpu`, so the BPF program can read a counter via `bpf_perf_event_read_value` |
| `PERCPU_ARRAY` | `last_pe` (`:55`), `kstack_scratch` (`:106`) | one independent copy **per CPU** — lock-free; the previous counter reading and the stack scratch never race across cores |
| `TASK_STORAGE` | `thread_ctrs` (`:62`) | one slot **per task**, auto-freed on task exit — exactly the lifetime of per-thread counter totals |
| `ARRAY` | `cfg` (`:69`), `ksym_next` (`:92`) | tiny fixed config: `cfg[0]` is the target tgid; `ksym_next` is a monotonic id counter |
| `RINGBUF` | `events` (`:76`) | the **kernel→userspace** stream; 4 MiB; samples and symbol definitions flow out through it |
| `LRU_HASH` | `ksym_ids` (`:85`) | address→id interning that **self-bounds**: an evicted entry is just re-resolved, harmless |

Three of these deserve a second look because they are the ones a beginner under-uses.

**Per-CPU maps** give each core its own copy of the value, so the program never needs a lock. `last_pe` holds "the previous counter reading on this CPU" — there is exactly one CPU running this code at this instant, so a per-CPU array is both correct and free of synchronization. sismo uses the same trick for `kstack_scratch`: a 64-entry kernel-stack buffer kept *off* the 512-byte BPF stack (which couldn't hold it) and out of the shipped record (`sched.bpf.c:99-101`).

**Task storage** is per-*task* (per-thread) state with the task's exact lifetime. `thread_ctrs` holds each thread's cumulative counter totals; the `BPF_F_NO_PREALLOC` flag means slots are allocated on first touch, and the kernel frees a task's slot when the task exits — sismo never has to track thread death. A `bpf_task_storage_get(..., BPF_LOCAL_STORAGE_GET_F_CREATE)` lazily creates the slot (`sched.bpf.c:224`).

**The ring buffer** is the one map userspace *consumes*. Unlike the per-fd mmap ring of Chapter 3, a BPF `RINGBUF` is a single MPSC queue shared by all CPUs, with a reserve/commit API: `bpf_ringbuf_reserve` carves out space, the program fills it, `bpf_ringbuf_submit` publishes it. sismo reserves a sample record, fills it, and submits:

```c
// src/c/sismo_bpf/sched.bpf.c:297
struct sismo_sample_rec *e = bpf_ringbuf_reserve(&events, sizeof(*e), 0);
if (!e)
  return 0;
e->hdr.type = SISMO_EVT_SAMPLE;
```

Note the `if (!e) return 0` — reserve can fail if the ring is full, and the verifier *forces* you to check the result before using the pointer (it's a nullable map pointer). Chapter 10 walks the full record; Chapter 11 walks the userspace consumer that drains it.

---

## 5.5 Hooks and helpers: where the program runs and what it can call

A program needs two things the language doesn't give it: a **hook** (an event to run at) and **helpers** (kernel functions it's allowed to call). Both are declared, not invented — you pick from what the kernel offers.

### Program types: the two hooks sismo uses

A BPF program's *type* is set by the `SEC(...)` annotation, and the type dictates both where it attaches and what its context argument is. sismo uses exactly two.

The first is a **`tp_btf` tracepoint** on the scheduler's context switch:

```c
// src/c/sismo_bpf/sched.bpf.c:234
SEC("tp_btf/sched_switch")
int BPF_PROG(on_sched_switch, bool preempt, struct task_struct *prev,
             struct task_struct *next) {
```

`tp_btf` is a **BTF-powered raw tracepoint**: it fires on the same `sched_switch` tracepoint that ftrace uses (Chapter 6), but instead of receiving marshalled trace fields it gets the *raw* kernel arguments, typed via BTF — here the outgoing and incoming `task_struct *` directly. It's cheaper (no field marshalling) and richer (full kernel structs) than a classic tracepoint. sismo uses it to credit the outgoing thread's counter delta at every context switch.

The second is a **`perf_event` program** — the type that runs on a PMU or timer overflow, the sampling-profiler hook:

```c
// src/c/sismo_bpf/sched.bpf.c:253
SEC("perf_event")
int on_tick(struct bpf_perf_event_data *ctx) {
```

This is the join between Chapter 3 and eBPF. In Chapter 3 a perf event overflow wrote a record into an mmap ring. Here, the *same* overflow runs `on_tick` in the kernel instead. The userspace loader opens the perf event with `perf_event_open` and then attaches the BPF program to its fd:

```zig
// src/linux_bpf_capture.zig:1220
const rc = linux.perf_event_open(&attr, -1, @intCast(cpu), -1, 0);
...
if (c.bpf_program__attach_perf_event(tick_prog, fd)) |link| {
    return .{ .fd = fd, .link = link, .precise_ip = want };
}
```

The `attr` here is the survey leader from Chapter 3 — a `HARDWARE` `cpu-cycles` event at period `1_000_003` (`linux_bpf_capture.zig:1165-1167`), the prime period chosen to avoid lock-stepping with round-frequency activity. So the overflow that fired a record in Chapter 3 now fires `on_tick`, which reads the counter, walks the stack, and submits a record of its own. (The `precise_ip` fallback loop you see here is Chapter 4's PEBS story — sismo requests precise sampling and degrades gracefully when the host, e.g. a KVM guest, lacks it.)

### Helpers: the curated API

A BPF program cannot call arbitrary kernel functions — only **helpers**, a fixed, verifier-aware set. sismo leans on three:

- **`bpf_get_stack`** captures a stack into a buffer — the kernel stack with flags `0`, the user stack with `BPF_F_USER_STACK` (`sched.bpf.c:282` and `:315`). This is the unwinder running *in the kernel*; how it unwinds (frame pointers vs DWARF/ORC) is Chapter 7.
- **`bpf_perf_event_read_value`** reads a PMU counter through the `PERF_EVENT_ARRAY` map, returning the raw count *plus* `enabled`/`running` times so a multiplexed-off interval can be scaled back up (`sched.bpf.c:195`) — the multiplexing scaling of Chapter 2, done in-kernel.
- **`bpf_get_smp_processor_id`** returns the current CPU index (`sched.bpf.c:187`), used to index the per-CPU `last_pe` slot.

Each helper has a verifier-known signature, so the verifier can keep tracking pointer types and ranges across the call — helpers are part of the proof, not an escape hatch from it.

### Why eBPF and not kprobes or ftrace directly

The obvious question, having seen `tp_btf/sched_switch`: ftrace can already trace `sched_switch` (Chapter 6), and kprobes can hook nearly any kernel function — so why eBPF? Because those are *attachment mechanisms*; eBPF is a *programmable callback layer that attaches to them*. ftrace and kprobes emit raw records you must drain and process in userspace. eBPF attaches your program to the same hooks and lets it decide, aggregate, and enrich in-kernel — credit a thread, filter to a subtree, intern a symbol — which is exactly the three things §5.1 said the naïve design couldn't do.

---

## 5.6 CO-RE and BTF: one binary, many kernels

Here is the problem that would otherwise sink the whole scheme. `sched.bpf.c` reads kernel-internal fields — `task->tgid`, `task->real_parent` (`sched.bpf.c:164-166`). But the *byte offset* of `tgid` inside `task_struct` differs across kernel versions and configs. A program compiled against one kernel's layout would read garbage on another. The naïve fix — compile the BPF program *on the target machine* against its headers — means shipping a compiler and kernel headers to every host. sismo ships neither.

The real fix is **CO-RE** ("Compile Once, Run Everywhere"). The program is compiled once, on the build host, against a *minimal* description of the kernel types — just the field *names* sismo reads, with placeholder offsets:

```c
// src/c/sismo_bpf/kernel_defs.h:41
struct task_struct {
  int pid;
  int tgid;
  char comm[16];
  struct task_struct *real_parent;
} __attribute__((preserve_access_index));
```

The magic is `__attribute__((preserve_access_index))` plus reading fields through the `BPF_CORE_READ` macro. `preserve_access_index` tells Clang to emit, for every field access, a **CO-RE relocation** — a record saying "this load reads field `tgid` of `task_struct`; patch its offset at load time." At load, libbpf reads the *running* kernel's **BTF** (the compact type information the kernel exposes at `/sys/kernel/btf/vmlinux`), looks up where `tgid` *actually* lives in this kernel, and rewrites the offset in the bytecode before the verifier sees it. One `sched.bpf.o`, correct on every kernel whose BTF names those fields. The header's comment says it outright: the offsets are placeholders, the relocation does the real work (`kernel_defs.h:38-40`).

This is also why `-g` was mandatory back in §5.2 (it emits the program's own BTF), why `kernel_defs.h` can be a 3 KB hand-written stub instead of a multi-megabyte `vmlinux.h` dump (sismo only reads a handful of fields), and why the build stays hermetic — no `bpftool`, no on-target compiler, no kernel-headers dependency. **libbpf** is the machinery that makes it all happen at load: parse the ELF, create the maps, apply the CO-RE relocations against target BTF, submit to the verifier, JIT, attach.

> **Note:** CO-RE relocates *field offsets within kernel types*. It does not relocate the *type's* memory layout for context structs the kernel itself rewrites. `bpf_perf_event_data` (`kernel_defs.h:57`) is read through the kernel's `convert_ctx_access` machinery, so only its field *offsets* must match the UAPI layout — which is why that one struct is x86-pinned (`-D__TARGET_ARCH_x86`) and modeled as an opaque register blob. The distinction is subtle; the comment at `kernel_defs.h:48-56` is the honest version.

---

## 5.7 What you now know

- **eBPF** loads a small program into the running kernel at a chosen **hook**, so you can decide, aggregate, and enrich *in-kernel* — the three things draining raw records cannot do.
- The pipeline is **restricted C → BPF bytecode → the verifier → JIT**: Clang's `-target bpf` backend emits an ELF object, libbpf submits it, the kernel verifies and JITs it. sismo bakes the object in with `@embedFile` and loads it with `bpf_object__load`.
- **The verifier** is a static theorem prover that proves safety on every path before load — bounded loops, no uninitialized reads, every access provably in-bounds, no leaked kernel pointers. It does not trust you; you write to make the proof go through (`= {}` to initialize, `i & (N-1)` to bound an index). A rejection looks like `EACCES`, indistinguishable from a permission error without the log.
- **Maps** are typed, kernel-resident state shared with userspace; the *type* is a design choice — `PERCPU` for lock-free per-core state, `TASK_STORAGE` for per-thread totals with task lifetime, `RINGBUF` for the kernel→userspace stream.
- **Program types** set the hook: **`tp_btf/sched_switch`** (a BTF-typed raw tracepoint) and **`perf_event`** (the sampling overflow hook — the same overflow as Chapter 3, now running your code). **Helpers** (`bpf_get_stack`, `bpf_perf_event_read_value`, `bpf_get_smp_processor_id`) are the curated, verifier-aware API.
- **CO-RE** + **BTF** + **libbpf** make one compiled object run across kernels: `preserve_access_index` emits offset relocations that libbpf patches at load against the target kernel's BTF.

You've seen what the verifier *demands* and how a BPF program reaches the kernel — but the `sched_switch` tracepoint sismo's `tp_btf` program rides on has a plainer, programmable-free sibling that Perfetto leans on for the scheduling timeline. The next chapter is the kernel's other tracer: ftrace, tracepoints, and reconstructing who ran on which CPU.

[« Chapter 4 — Skid, and the hardware that fixes it (PEBS/IBS)](04-skid-and-pebs.md)  ·  [Chapter 6 — ftrace and the scheduler timeline »](06-ftrace-and-scheduling.md)
