# Chapter 10 — The Linux CPU profiler I: the BPF programs

*Prerequisite: [Chapter 9 — The shape of sismo](09-the-shape-of-sismo.md). Chapter 5 taught what eBPF is and what the verifier demands in the abstract; Chapter 9 showed where the BPF collector sits in sismo's data flow. This chapter is the kernel side made concrete: the **two BPF programs** and **eight maps** in `sched.bpf.c` that turn a PMU overflow into a stack sample with per-thread counters — and the **wire format** that carries each sample out to userspace.*

The kernel side of sismo's Linux CPU profiler is a single file, `src/c/sismo_bpf/sched.bpf.c`, compiled to a BPF object at build time and `@embedFile`'d into the binary (Chapter 11 covers the loader; Chapter 16 covers the build step). Citations are against the tree at `/home/zim/dev/sismo-test/sismo`; the quoted function or struct name is the reliable anchor if a line number has drifted. This is also where the verifier abstractions of Chapter 5 stop being abstractions: every `#pragma unroll`, every `dc = {}`, every `i & (N-1)` in this file exists because a real verifier on kernel 6.8 rejected the version without it. We flag those fixes lightly here; [Chapter 18 — The Linux fix](18-the-linux-fix.md) tells the full story.

---

## 10.1 The naïve design, and why a sampling profiler lives in two places

Imagine the obvious in-kernel CPU profiler: one program, attached to a periodic timer, that on each tick grabs the running thread's stack and ships it out. That is most of what sismo does — and it is exactly the `on_tick` program below. But a stack alone answers *where* the program was, not *how much* of each hardware resource it burned getting there. sismo wants more: for every sample it carries the running thread's cumulative **PMU counters** — cycles, instructions, cache-misses, branch-misses, and the rest of the Top-Down set from Chapter 2 — so the trace can say not just "we spent time in `zap_pte_range`" but "we spent *these cycles and these cache-misses* there."

That ambition is what forces two programs instead of one. The naïve "read counters on every tick" undercounts a thread that runs for a long time without being sampled, and — worse — a thread that runs *between* two ticks on a different CPU and then yields. Counters are a running total per CPU; to credit them to the right *thread* you must read and diff them at every moment a thread stops running, not just when the timer happens to fire. There are two such moments:

```
  ┌──────────────────────────────────────────────────────────────┐
  │  on_sched_switch  (tp_btf/sched_switch)                       │
  │    fires: every context switch                                │
  │    job:   diff counters, credit the OUTGOING thread.          │
  │           No sample emitted — the totals ride out on the      │
  │           next tick that samples this thread.                 │
  ├──────────────────────────────────────────────────────────────┤
  │  on_tick          (perf_event, PMU/timer overflow)            │
  │    fires: per-CPU sampler overflow (the statistical sample)   │
  │    job:   diff counters, credit the RUNNING thread, capture   │
  │           kernel + user stack + data_addr, emit a sample.     │
  └──────────────────────────────────────────────────────────────┘
```

`sched_switch` is the accountant that closes the books at every run-boundary; `on_tick` is the photographer that shows up `~1000` times a second. Both read the same counters through the same helper. The file's own header comment says it plainly:

```c
// src/c/sismo_bpf/sched.bpf.c:15
//   sched_switch  -> credit the outgoing thread (exact run-boundary totals)
//   perf_event    -> a per-CPU timer tick: credit the *running* thread (flushes
//                    long-running threads that rarely switch out) AND capture
//                    its stack — both the periodic counter flush and the CPU
//                    profile.
```

The key term to fix now: **credit**. To credit a thread is to add an interval's counter delta to that thread's private running total. The total lives in a map, survives across switches, and is read back out — whole — by the next tick that happens to sample that thread.

---

## 10.2 The maps: eight shared regions, each with a job

A BPF program has no globals it can trust across invocations and a 512-byte stack it must not overflow. Everything that must persist, be shared between the two programs, or be larger than a few words lives in a **map** — a kernel-resident, typed key/value region the verifier knows the bounds of. `sched.bpf.c` declares eight. Read them as the program's entire state, because they are:

| Map | Type | Holds |
|---|---|---|
| `counters_pe` | `PERF_EVENT_ARRAY` | one parked perf-event fd per **(counter slot, CPU)** — userspace fills it |
| `last_pe` | `PERCPU_ARRAY` | the previous counter reading on this CPU, for diffing |
| `thread_ctrs` | `TASK_STORAGE` | each thread's **cumulative** per-counter totals |
| `cfg` | `ARRAY[1]` | `cfg[0]` = the target tgid (0 = profile everything) |
| `events` | `RINGBUF` (4 MiB) | the one-way channel of records to userspace |
| `ksym_ids` | `LRU_HASH` | kernel address → interned symbol id |
| `ksym_next` | `ARRAY[1]` | the monotonic id allocator |
| `kstack_scratch` | `PERCPU_ARRAY` | scratch for the kernel stack, off the BPF stack |

Three of these types deserve a beat, because they are doing load-bearing work the naïve design would get wrong.

### `TASK_STORAGE` — per-thread state, freed for you

`thread_ctrs` is where each thread's running counter totals live. It could have been a hash map keyed by tid — but then sismo would have to garbage-collect entries for threads that exit, and on a busy server threads churn constantly. **Task storage** is a map type the kernel attaches *to the task struct itself*: look it up with a `task_struct` pointer, and the entry is freed automatically when the task exits.

```c
// src/c/sismo_bpf/sched.bpf.c:62
struct {
  __uint(type, BPF_MAP_TYPE_TASK_STORAGE);
  __uint(map_flags, BPF_F_NO_PREALLOC);
  __type(key, int);
  __type(value, struct sismo_counters);
} thread_ctrs SEC(".maps");
```

`BPF_F_NO_PREALLOC` is mandatory for task storage — the entry is created lazily on first `credit`, not pre-allocated for every task on the system. The comment at `:22` states the payoff: "Per-thread totals live in TASK_STORAGE (auto-freed on task exit)." No cleanup code anywhere in the file, because there is nothing to clean up.

### `PERCPU_ARRAY` — lock-free scratch

`bpf_get_stack` needs somewhere to write up to 64 kernel addresses (512 bytes), and that *cannot* be the 512-byte BPF stack — the rest of `on_tick`'s locals would not fit. The naïve fix, a single shared buffer, would race: two CPUs sampling at once would stomp each other's stacks. A **per-CPU array** gives every CPU its own copy of the single entry, so the lookup needs no lock and no coordination — the CPU running the program is the only writer of its slot.

```c
// src/c/sismo_bpf/sched.bpf.c:106
struct {
  __uint(type, BPF_MAP_TYPE_PERCPU_ARRAY);
  __uint(max_entries, 1);
  __type(key, __u32);
  __type(value, struct sismo_kstack);
} kstack_scratch SEC(".maps");
```

`last_pe` is per-CPU for the same reason: the "previous counter reading" is a property of a CPU's hardware counters, and each CPU diffs against its own.

### `RINGBUF` — the one-way door

`events` is a 4 MiB **ring buffer**, the streaming channel from kernel to userspace introduced in Chapter 5. Both programs reserve space in it and submit records; the worker thread in Chapter 11 drains it. Note the size is asserted in the declaration itself — `1 << 22` is 4 MiB — and it is the single point through which *every* sample and *every* kernel-symbol definition leaves the kernel.

```c
// src/c/sismo_bpf/sched.bpf.c:76
struct {
  __uint(type, BPF_MAP_TYPE_RINGBUF);
  __uint(max_entries, 1 << 22);  // 4 MiB
} events SEC(".maps");
```

`counters_pe`, the `PERF_EVENT_ARRAY`, is the seam to Chapter 11: userspace opens one counting perf event per `(slot, cpu)` and parks the fd at index `slot * SISMO_MAX_CPUS + cpu`. The BPF side never opens a counter; it only *reads* the ones userspace parked, by that same index arithmetic. Slots userspace left empty read back as errors and are credited 0 — which is why the program can be written for a fixed `SISMO_MAX_COUNTERS = 12` even on a CPU that supplies fewer.

---

## 10.3 read_advance: diffing multiplexed counters

Here is the obvious question: a perf counter is a monotonic total since the event was enabled. How do you turn "cycles since boot-ish" into "cycles this thread burned in this interval"? You diff it against the value at the previous read on the same CPU — that is what `last_pe` stores, and what **read_advance** does.

But Chapter 2 left a complication: there are more counter events parked than the PMU has physical counters, so the kernel **multiplexes** — it time-shares groups of events on and off the hardware and rotates them at the timer tick. An event that was scheduled *off* for part of an interval undercounts. The kernel hands you the cure alongside the count: for every event, `bpf_perf_event_read_value` reports not just the counter but `enabled` (wall time the event was active) and `running` (time it was actually on hardware). When the two diverge, you **scale** the raw delta back up — `final = raw × enabled/running` — exactly the multiplexing-scaling formula from Chapter 2, now in kernel C:

```c
// src/c/sismo_bpf/sched.bpf.c:199
__u64 dcount = val.counter - last->c[s];
__u64 den = val.enabled - last->en[s];
__u64 drun = val.running - last->run[s];
...
__u64 scaled = dcount;
if (drun > 0 && den > drun) {
  __u64 max_den = drun * 8;
  if (den > max_den)
    den = max_den;
  scaled = dcount * den / drun;
}
```

Read it back. `dcount` is the raw count this interval; `den` and `drun` are how long the event was *enabled* versus actually *running* during it. If the event ran the whole time (`den == drun`), `scaled` stays equal to `dcount` — no estimation. Only when `den > drun` — the event was multiplexed off for part of the interval — does the scale-up kick in. The `den > drun` guard and the `drun > 0` guard are not decoration: an interval where the event never ran (`drun == 0`) keeps the raw 0 rather than dividing by zero, and the cap at `drun * 8` clamps a wild ratio (an event that ran for a sliver produces an `enabled/running` that would otherwise blow the multiply up by orders of magnitude — and could overflow the `u64`). This is **derived, not decreed**: the 8× ceiling is the largest scale-up sismo trusts; beyond it the estimate is noise.

The function's other job is in its name — *advance*. After diffing, it writes the fresh `counter/enabled/running` back into `last_pe`, and it does so **unconditionally**, on every read, even for threads outside the target process:

```c
// src/c/sismo_bpf/sched.bpf.c:216
last->c[s] = val.counter;
last->en[s] = val.enabled;
last->run[s] = val.running;
```

> The one rule of this file: **last_pe advances on every read, regardless of who ran.** A delta is the difference between two reads; if you skip the advance for a thread you don't care about, the *next* thread's delta silently absorbs the skipped thread's counts. Filtering must happen at *emit* time (10.5), never at *read* time. Get this wrong and every thread's counts are contaminated by whatever ran before it.

---

## 10.4 on_sched_switch: closing the books at every boundary

The first program is the accountant. It attaches to `tp_btf/sched_switch` — a **BTF-powered raw tracepoint** (Chapter 5), which is the cheap, typed way to hook the scheduler: the kernel hands the program the real `task_struct *prev` and `task_struct *next` directly, no marshalling. On every context switch it diffs the counters and credits the delta to the thread that just stopped running:

```c
// src/c/sismo_bpf/sched.bpf.c:234
SEC("tp_btf/sched_switch")
int BPF_PROG(on_sched_switch, bool preempt, struct task_struct *prev,
             struct task_struct *next) {
  struct sismo_counters dc = {};
  read_advance(&dc);
  credit(prev, &dc);
  return 0;
}
```

Four lines of body, and one of them is a verifier scar. The `dc = {}` zero-initialization looks redundant — `read_advance` fills `dc` — until you notice `read_advance` *early-returns without writing* if its `last_pe` lookup comes back null. The verifier cannot prove the lookup is non-null (any map lookup is verifier-nullable), so it must assume the path where `dc` is left untouched, and then `credit` reads it. On kernel 6.8 that is rejected as an uninitialized stack read — the literal message is `R9 !read_ok`. `dc = {}` is the fix, and the comment at `:237` records exactly that. This is a preview of [Chapter 18 — The Linux fix](18-the-linux-fix.md), where the same class of bug appears three times.

Note what is *not* here: no target filter, and no sample emission. `credit(prev, ...)` runs for **every** thread on the system, unconditionally — the comment at `:243` calls it "this hot per-switch path stays a cheap unconditional update." The reason is subtle and is the whole architecture: by crediting every thread always, a process the workload forks *already has accurate counters* by the time `on_tick` first samples it. The filter lives downstream, at emit. The accountant counts everyone; the photographer decides whose picture to ship.

`credit` itself is the small mirror of `read_advance` — it fetches (or lazily creates) the thread's task-storage entry and adds the deltas in:

```c
// src/c/sismo_bpf/sched.bpf.c:222
struct sismo_counters *tc =
    bpf_task_storage_get(&thread_ctrs, t, 0, BPF_LOCAL_STORAGE_GET_F_CREATE);
if (!tc)
  return 0;
#pragma unroll
for (int s = 0; s < SISMO_MAX_COUNTERS; s++)
  tc->v[s] += dc->v[s];
```

`BPF_LOCAL_STORAGE_GET_F_CREATE` is the flag that makes the first `credit` for a thread allocate its entry; subsequent credits find it. The `#pragma unroll` is the verifier-friendly way to write a fixed 12-iteration loop — the verifier prefers a fully-unrolled, statically-bounded loop here over a runtime one.

---

## 10.5 on_tick: the sample, captured

The second program is the photographer, attached as a `perf_event` program to a per-CPU sampler that overflows roughly `~1000` times a second. (Chapter 11 opens that sampler; its survey leader is a `HARDWARE` cpu-cycles event with period `1_000_003` — a prime near a million, the same "avoid lock-step with round-frequency timers" idiom as Brendan Gregg's 99 Hz, lifted to the cycle domain.) `on_tick` does five things in order, and the order matters.

**First, account.** Same opening as `sched_switch` — zero-init `dc`, `read_advance` — so the running thread's counters are current up to this instant.

**Second, filter — at emit, finally.** This is where the target filter the accountant skipped lands:

```c
// src/c/sismo_bpf/sched.bpf.c:261
struct task_struct *cur = bpf_get_current_task_btf();
__u32 tgt = target_tgid();
__u32 tgid = BPF_CORE_READ(cur, tgid);
if (tgt != 0 && !task_in_target_tree(cur, tgt))
  return 0;
```

`task_in_target_tree` is one of sismo's real fixes (the full account is in Chapter 18). The naïve filter is `tgid == tgt` — sample only the exact pid. But a server like a trace-processor pool does its CPU work in *forked worker processes*; filtering on the exact pid records zero samples while the tree is pegged. So sismo walks the `real_parent` chain instead, matching the process subtree the workload forked — the same thing `perf record` achieves with event inheritance:

```c
// src/c/sismo_bpf/sched.bpf.c:158
#pragma unroll
for (int i = 0; i < 24; i++) {
  if (!task)
    break;
  if ((__u32)BPF_CORE_READ(task, tgid) == tgt)
    return 1;
  struct task_struct *parent = BPF_CORE_READ(task, real_parent);
  if (parent == task)
    break;  // pid 1 is its own real_parent
  task = parent;
}
```

`BPF_CORE_READ` is **CO-RE** in action (Chapter 5): the field offsets of `tgid` and `real_parent` are placeholders in `kernel_defs.h` (`:41`), relocated at load time against the running kernel's BTF — which is why sismo ships one BPF object that works across kernel versions with no on-target compiler. The walk is bounded to 24 levels because the verifier *must* see a fixed bound (`break` on the `pid 1 → real_parent == self` fixpoint stops the walk early in practice).

**Third, the kernel stack — names, not addresses.** `bpf_get_stack` with flag 0 captures the in-kernel frames the tick interrupted. But sismo never lets a kernel address reach userspace — a raw kernel address would leak the **KASLR** slide. Instead it resolves each address to a symbol *id* in-kernel, emitting a one-time `SISMO_EVT_KSYM` definition (id → name) to the ringbuf the first time it sees an address, *ahead* of the sample that uses the id:

```c
// src/c/sismo_bpf/sched.bpf.c:290
for (int i = 0; i < SISMO_MAX_KERNEL_STACK && i < nr_kernel; i++) {
  __u32 j = (__u32)i & (SISMO_MAX_KERNEL_STACK - 1);
  barrier_var(j);  // stop clang folding j back to i + strength-reducing
  ks->id[j] = resolve_ksym(ks->addr[j]);
}
```

This loop is a verifier battlefield, and the two oddities are both fixes. It is a *real* bounded loop, not `#pragma unroll`, because `resolve_ksym` inlines a ringbuf reserve plus a `bpf_snprintf` — 64 unrolled copies would blow the 512-byte BPF stack. And the index is masked, `j = i & (SISMO_MAX_KERNEL_STACK - 1)`, with `barrier_var(j)` to stop clang strength-reducing `j` back to `i`. Why mask an index that is already `< 64`? Because the 6.8 verifier loses the `i < 64` bound through the `i < nr_kernel` conjunction and can no longer prove the map-value access `ks->id[i]` is in range; the mask hands it the bound back unconditionally. Chapter 18 quotes the rejection (`invalid access to map value off=768`). Inside `resolve_ksym`, the name comes from the kernel's own `%pB` format — a kallsyms lookup for a return address — via `bpf_snprintf` (`:140`); userspace keeps the bare name and strips the `+0xoff/0xsize`.

**Fourth, the sample record.** Reserve a `sismo_sample_rec` in the ringbuf, fill the header, copy the cumulative counters out of task storage, capture the *user* stack (`BPF_F_USER_STACK`), and copy in the kernel symbol ids:

```c
// src/c/sismo_bpf/sched.bpf.c:297
struct sismo_sample_rec *e = bpf_ringbuf_reserve(&events, sizeof(*e), 0);
if (!e)
  return 0;
e->hdr.type = SISMO_EVT_SAMPLE;
e->hdr.tid = BPF_CORE_READ(cur, pid);
e->hdr.pid = tgid;
e->hdr.cpu = bpf_get_smp_processor_id();
e->hdr.timebase = (unsigned int)bpf_get_attach_cookie(ctx);
...
e->data_addr = ctx->addr;
```

Two fields earn a look. `timebase` is `bpf_get_attach_cookie(ctx)` — the per-link attach cookie userspace set when it attached `on_tick` to *this* CPU's sampler (Chapter 11). It identifies *which* sampler/timebase overflowed, so a focus run with a second leader can tell its samples apart; it is 0 on the single-timebase survey path. And `data_addr = ctx->addr` is the **data linear address** from Chapter 4: the kernel fills `ctx->addr` only when the leader event sampled `PERF_SAMPLE_ADDR` — the cache focus's precise load event — and 0 otherwise. That one `u64` is what lets the trace say *which* memory region a cache miss landed in.

**Fifth, submit.** `bpf_ringbuf_submit(e, 0)` commits the record. From the worker thread's point of view (Chapter 11), a `SISMO_EVT_SAMPLE` has just appeared, preceded by any new `SISMO_EVT_KSYM` definitions it references.

---

## 10.6 The wire format: fieldname (offset) = meaning

The two sides — BPF C and Zig userspace — must agree on byte layout, and `sismo_bpf.h` is the contract. It is written in *only* universal scalar types (`unsigned int` = u32, `unsigned long long` = u64) so the *same header* compiles under the BPF target and through Zig's `@cImport` (`:6`). Every record's first `unsigned int` is an `enum sismo_event_type` tag, so userspace dispatches on the leading u32:

```c
// src/c/sismo_bpf/sismo_bpf.h:39
struct sismo_hdr {
  unsigned int type;          // enum sismo_event_type
  unsigned int tid;           // thread id (kernel task_struct.pid)
  unsigned int pid;           // process id / tgid
  unsigned int cpu;           // SAMPLE: CPU the sample fired on
  unsigned int timebase;      // SAMPLE: which sampler/timebase fired
  unsigned int nr_frames;     // SAMPLE: valid entries in stack[]
  unsigned int nr_kernel_frames;  // SAMPLE: valid entries in kernel_ids[]
  unsigned long long ts;      // CLOCK_MONOTONIC ns
};
```

The sample record wraps that header with the payload — and the field order is the wire layout:

- `data_addr (u64)` = the PERF_SAMPLE_ADDR / Data_LA value; 0 unless a precise load event carried it.
- `counters[12] (u64)` = the running thread's cumulative reading of the event parked in `counters_pe` slot `i`; slots with no event read 0.
- `stack[64] (u64)` = user PCs, **leaf-first**.
- `kernel_ids[64] (u32)` = kernel-symbol ids (defined by `SISMO_EVT_KSYM`), **leaf-first** — opaque ids, never addresses.

```c
// src/c/sismo_bpf/sismo_bpf.h:57
struct sismo_sample_rec {
  struct sismo_hdr hdr;
  unsigned long long data_addr;
  unsigned long long counters[SISMO_MAX_COUNTERS];
  unsigned long long stack[SISMO_MAX_STACK];
  unsigned int kernel_ids[SISMO_MAX_KERNEL_STACK];
};
```

The second record type is the symbol definition. `sismo_ksym_rec.type` deliberately aliases `sismo_hdr.type` — same first field, same offset — so the dispatching `type` read works for both:

```c
// src/c/sismo_bpf/sismo_bpf.h:73
struct sismo_ksym_rec {
  unsigned int type;  // = SISMO_EVT_KSYM (aliases sismo_hdr.type)
  unsigned int id;
  char name[SISMO_KSYM_NAME_MAX];
};
```

The whole protocol is two record types sharing a leading tag, flowing one way through one ringbuf. Userspace reads `type` at offset 0, and either updates its id→name table (KSYM) or interns the callstack and emits a Perfetto `PerfSample` (SAMPLE). That second path is Chapter 11.

---

## 10.7 The whole kernel side, in one picture

```
   userspace (Ch.11)                      kernel (sched.bpf.c)
   ─────────────────                      ────────────────────
   open N perf events                     ┌─────────────────────────┐
   per (slot,cpu) ───── park fds ───────► │ counters_pe (PERF_EVENT) │
   write target tgid ── set ────────────► │ cfg[0]                   │
                                          └─────────────────────────┘
                                                    ▲ read_advance reads
                          every switch    ┌─────────┴──────────┐
   sched_switch ────────────────────────► │ on_sched_switch    │
                                          │  diff vs last_pe   │──┐ credit
                          ~1000 Hz/CPU    │  credit(prev)      │  │ delta
   per-CPU sampler ─────────────────────► ├────────────────────┤  ▼
   (PMU/timer overflow)                   │ on_tick            │ ┌──────────────┐
                                          │  diff vs last_pe   │ │ thread_ctrs  │
                                          │  filter: subtree?  │ │ (TASK_STORAGE)│
                                          │  bpf_get_stack ×2  │ └──────────────┘
                                          │  resolve_ksym ───► ksym_ids/ksym_next
                                          │  reserve+submit ─┐ │
                                          └──────────────────┼─┘
                                                             ▼
   worker thread  ◄──── drain ─────────  events (RINGBUF, 4 MiB)
   (KSYM defs, then SAMPLE records)
```

Every counter delta is read against `last_pe` and credited to a thread in `thread_ctrs`; every tick that survives the subtree filter ships one sample — counters, two stacks, data address — out through `events`. The loader on the left of this picture is Chapter 11.

---

## 10.8 What you now know

- sismo's Linux CPU profiler is **two BPF programs**: **`on_sched_switch`** (a `tp_btf` raw tracepoint, the accountant — diffs and **credits** the outgoing thread on every context switch) and **`on_tick`** (a `perf_event` program, the photographer — credits the running thread and emits a sample on each PMU/timer overflow).
- State lives in eight **maps**, each chosen for its job: **`TASK_STORAGE`** for per-thread totals (auto-freed on exit), **`PERCPU_ARRAY`** for lock-free per-CPU scratch and previous readings, a 4 MiB **`RINGBUF`** as the one-way channel, a **`PERF_EVENT_ARRAY`** holding the fds userspace parks, and an **`LRU_HASH`** for kernel-symbol interning.
- **`read_advance`** turns monotonic counter totals into per-interval deltas by diffing against **`last_pe`**, and applies multiplexing **scaling** (`raw × enabled/running`, capped 8×) for events the kernel time-shared off the hardware.
- The one rule: **`last_pe` advances on every read**; filtering happens at *emit* (`task_in_target_tree` walks the `real_parent` subtree), never at read.
- Kernel addresses never leave the kernel: each is resolved via **`%pB`** to a symbol id and emitted once as a **`SISMO_EVT_KSYM`** definition, so the trace carries names without leaking the **KASLR** slide.
- The **wire format** (`sismo_bpf.h`) is two record types sharing a leading `type` tag, carrying the cumulative **counters**, the **data linear address**, and leaf-first user PCs plus kernel symbol ids.
- The verifier scars — `dc = {}`, the masked `i & (N-1)` index, the bounded 24-level parent walk — are not style; they are the price of passing the 6.8 verifier, told in full in [Chapter 18 — The Linux fix](18-the-linux-fix.md).

This file produces bytes in a ringbuf, but nothing has loaded it, parked a single counter fd, or drained a single record yet — who opens the perf events, attaches these programs per CPU, and turns each record into a Perfetto `PerfSample`? That is the userspace loader.

[« Chapter 9 — The shape of sismo](09-the-shape-of-sismo.md)  ·  [Chapter 11 — The Linux CPU profiler II: the Zig loader »](11-bpf-loader-zig.md)
