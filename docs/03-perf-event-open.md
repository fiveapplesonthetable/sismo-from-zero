# Chapter 3 — perf_event_open, the one syscall

*Prerequisite: [Chapter 2 — The machine's fitness tracker: the PMU](02-the-pmu.md). You now know the PMU is a wall of counters that can either accumulate totals or overflow on a chosen event; this chapter is about the single syscall that arms them — `perf_event_open` — its one sprawling config struct, the three ways you can aim it (per-thread, per-CPU, system-wide), and the lock-free `mmap` ring through which a sampled stream reaches userspace without a syscall per sample.*

All sismo citations are against the tree at `/home/zim/dev/sismo-test/sismo`; the load-bearing file here is `src/linux_bpf_capture.zig` (the Zig that opens the events), with a glance at `src/focus_presets.zig`.

---

## 3.1 One syscall to rule the counters

Recall the two modes from Chapter 2: a PMC can *count* (read an accumulated total) or *sample* (overflow after N events and snapshot the machine). The obvious question is: which syscall sets that up? You might expect a small family — `pmu_count_open`, `pmu_sample_start`, `pmu_read` — one per verb.

There is exactly one: **`perf_event_open(2)`**. It does not take a verb. It takes a description — a single large struct, **`perf_event_attr`**, that says *what* to measure (event), *how* (count vs sample, how precise), and a few syscall arguments that say *whose* code to watch. You hand the kernel that description; you get back a **file descriptor**. Everything after is done *to* that fd: `read()` it for a count, `ioctl()` it to enable/reset, `mmap()` it to drain a sample stream, `close()` it to tear the event down. The counter is a file.

That design choice — *the event is a file* — is why a profiler can be just a program: no driver, no privileged daemon in the common case (Chapter 19 covers `perf_event_paranoid`), a counter the kernel reclaims when your process dies. The cost is that the whole expressive surface of the PMU squeezes through one struct, so `perf_event_attr` is enormous — dozens of fields and bit-flags. The good news: sismo only ever sets a handful, and we'll set exactly those, one at a time.

The C prototype, for orientation:

```c
int perf_event_open(struct perf_event_attr *attr,
                    pid_t pid, int cpu, int group_fd, unsigned long flags);
```

`attr` is the *what/how*. `pid` and `cpu` are the *whose* (§3.3). `group_fd` ties events together so they count over the same window (§3.4). Sismo calls this through Zig's `std.os.linux`, which exposes the same struct as `linux.perf_event_attr` and the syscall as `linux.perf_event_open`.

> Litmus test for this chapter: when you finish, the `perf_event_open(2)` man page — all of it, the `struct perf_event_attr` field list included — should read as a checklist of decisions you already understand, not a wall.

---

## 3.2 The attr struct: type, config, and "how often"

Imagine the naïve design for "what to measure": one integer, the event number. It breaks immediately, because event numbers are not universal — "cycles" is one raw code on Intel, another on AMD, another on ARM. So `perf_event_attr` splits the *what* into two fields that work together: **`type`** picks a *namespace*, and **`config`** picks an event *within* it.

The namespaces matter, so name them now. `PERF_TYPE_HARDWARE` is a portable enum of common events — `cpu-cycles`, `instructions`, `cache-misses` — that the kernel maps to whatever raw code the running CPU uses. `PERF_TYPE_RAW` is the escape hatch: `config` is the literal model-specific event-select code, for events the portable enum doesn't name. (There are others — `SOFTWARE` for kernel-counted events like context switches, `TRACEPOINT` — but sismo's counters use only these two.) sismo encodes that very split as a Zig **tagged union**:

```zig
// src/linux_bpf_capture.zig:49
const Src = union(enum) {
    hw: linux.PERF.COUNT.HW,
    raw: u32,
};
```

A `Src` is *either* a `hw` (a value of the portable hardware-event enum) *or* a `raw` (a 32-bit PMU code) — never both, and the compiler forces you to handle each case. Watch how `openCounter` reads it back to fill the two attr fields:

```zig
// src/linux_bpf_capture.zig:1108
var attr = std.mem.zeroes(linux.perf_event_attr);
attr.size = @sizeOf(linux.perf_event_attr);
switch (src) {
    .hw => |h| {
        attr.type = .HARDWARE;
        attr.config = @intFromEnum(h);
    },
    .raw => |r| {
        attr.type = .RAW;
        attr.config = r;
    },
}
```

Three details, each load-bearing. `std.mem.zeroes` zeroes the whole struct first — important, because an unset attr field means "default" and a stray bit means "I asked for something I didn't." Setting `attr.size = @sizeOf(...)` is the kernel's forward/backward-compatibility handshake: the struct has grown across kernel versions, and you tell the kernel *which* version you compiled against so it knows how many bytes to read. And the `switch` is the tagged union paying off — `.hw` yields the enum value `h`, which `@intFromEnum` turns into the integer `config`; `.raw` drops the raw code straight in. The `|h|` and `|r|` are *captures*: the payload of whichever variant matched, bound to a name for that arm only.

### Sample period vs sample frequency

That covers counting. For *sampling*, attr needs one more thing: how often to overflow. There are two ways to say it, and they share storage — a union the man page calls `sample_period` / `sample_freq`. **`sample_period`** is exact: "overflow once every N events" (every N cycles, every N cache misses). **`sample_freq`** asks the kernel to *target* a rate — "give me ~99 samples a second" — and the kernel continuously adjusts the period to hit it. (Recall the 99 Hz idiom from Chapter 1: a prime-ish rate, off the round-number timers, so samples don't lock-step with periodic work.)

sismo chooses *period*, deliberately, and the comment says why:

```zig
// src/linux_bpf_capture.zig:1209
attr.sample_period_or_freq = cfg.period; // freq mode left off
```

A fixed period means every sample is the same-sized slice of the underlying event — exactly one overflow's worth of cycles. That is the denominator sismo's per-sample counter math wants (the counter deltas in Chapter 10 are read *per overflow*); frequency mode, by moving the period around under your feet, would make "how many cycles did this sample represent" a moving target. The single field name `sample_period_or_freq` is Zig's std being honest about the C union: it is *one* slot of storage, and a separate flag (which sismo leaves off) decides how the kernel reads it.

Where does that period come from? Not a magic constant — it is *derived* (Chapter 2's "derived, not decreed" rule). The survey sampler uses `1_000_003`:

```zig
// src/linux_bpf_capture.zig:1164
const p = focus orelse return .{
    .typ = .HARDWARE,
    .config = cycles_config,
    .period = 1_000_003,
    .precise_ip = 0,
};
```

Read it off: overflow every ~1,000,003 CPU cycles. On a 3 GHz core that is roughly 3,000 samples per second per CPU — a survey rate. The `003` is not decoration: a *prime* period avoids aliasing against any loop in the workload whose iteration count happens to be a round multiple of the period (the same anti-lock-step logic as 99 Hz, applied in the cycle domain). `focus orelse return ...` is Zig's **optional**: `focus` is a `?FocusPreset`, and `orelse` supplies the value to use when it is null — here, the whole survey config. We will meet the non-null branch in §3.5.

---

## 3.3 Whose code? pid, cpu, and the three scopes

The naïve question: I opened a cycles counter — *whose* cycles does it count? The answer lives entirely in the syscall's `pid` and `cpu` arguments, and their combination gives three scopes:

| `pid` | `cpu` | scope | counts… |
|---|---|---|---|
| `>0` | `-1` | **per-thread** | one thread, wherever it runs, following it across CPUs |
| `-1` | `>=0` | **per-CPU** | one CPU, whatever runs on it |
| `pid`, `cpu` both `-1` (in a cgroup/`pid==0` variants exist) | — | **system-wide / per-task-per-cpu** | combinations of the above |
| `-1` | `>=0`, run as root | **system-wide per-CPU** | *every* thread on that CPU |

The distinction is not cosmetic. A per-thread event migrates with its thread, so the kernel saves and restores the counter on every context switch — accurate for one thread, but it can't see code on a CPU while *another* thread holds it. A per-CPU event is nailed to a core and counts whatever runs there — the natural fit for a *sampling profiler*, which wants to catch whatever is on-CPU at each overflow, regardless of which thread that is.

sismo opens *system-wide per-CPU*. Look at the actual syscall arguments:

```zig
// src/linux_bpf_capture.zig:1120
const rc = linux.perf_event_open(&attr, -1, @intCast(cpu), group_fd, 0);
```

`pid = -1`, `cpu = <this CPU>`. That is "watch everything on CPU N." The same shape opens the sampler:

```zig
// src/linux_bpf_capture.zig:1220
const rc = linux.perf_event_open(&attr, -1, @intCast(cpu), -1, 0);
```

Which raises an obvious objection. If sismo watches *every* CPU and *every* thread, how does it profile only the one program you asked it to record? Most profilers answer this with the attr's **`inherit`** flag: open a *per-thread* event on the target with `inherit` set, and the kernel automatically clones the event onto every child the target forks — so a forking server's worker processes get counted for free. It is the natural, blessed mechanism.

sismo does *not* set `inherit`. It opens the broad per-CPU events and then filters *in the kernel*, in the BPF program, by walking the sampled task's `real_parent` chain to see whether it descends from the target:

```c
// src/c/sismo_bpf/sched.bpf.c:158
static __always_inline bool task_in_target_tree(struct task_struct *task,
                                                __u32 tgt) {
#pragma unroll
  for (int i = 0; i < 24; i++) {
    if (!task) break;
    if ((__u32)BPF_CORE_READ(task, tgid) == tgt) return 1;
    struct task_struct *parent = BPF_CORE_READ(task, real_parent);
    if (parent == task) break;  // pid 1 is its own real_parent
    task = parent;
  }
  return 0;
}
```

Why trade the blessed mechanism for a hand-rolled tree-walk? Because the filtering happens *after* a sample is already captured, sismo gets a property `inherit` can't give: the same per-CPU events also feed the scheduler accounting in Chapter 10, and the sampler can credit cycles to *any* thread it catches, then decide subtree membership at attribution time. The honest cost — and this is a real fix the book documents in [Chapter 18 — The Linux fix: a reviewer's guide](18-the-linux-fix.md) — is that a parent-walk and perf's event-inheritance disagree on edge cases (a reparented grandchild whose original parent died gets adopted by pid 1 and falls out of the subtree). For now, take away only this: *the scope is decided by `pid`/`cpu` at `open` time, and sismo opens the widest scope and narrows later.*

---

## 3.4 Groups: counting over the same window

A subtle problem the PMU created and §3.2 left open. Chapter 2 said the kernel *multiplexes* counters when you ask for more events than there are physical PMCs — it time-shares them and scales the results. That is fine for independent totals. But suppose you want a *ratio* — instructions per cycle, say — and the two counters were each running during *different* slices of the multiplexing rotation. Now your numerator and denominator cover different windows, and the ratio is garbage.

The fix is the syscall's fourth argument, `group_fd`, and the concept of an **event group**. Pass `-1` and the event you open becomes a **group leader**, starting a new group. Pass an existing event's fd and your new event *joins* that leader's group. The kernel then guarantees the whole group is scheduled onto the PMU *as a unit* — all on, or all off, together — so members always count over the *same* window and their ratios are exact. sismo's `openCounter` is built precisely around this argument:

```zig
// src/linux_bpf_capture.zig:1107
fn openCounter(cpu: u32, src: Src, group_fd: i32) ?i32 {
    // ... fill attr from src (§3.2) ...
    const rc = linux.perf_event_open(&attr, -1, @intCast(cpu), group_fd, 0);
    const s: isize = @bitCast(rc);
    return if (s < 0) null else @intCast(s);
}
```

The function returns `?i32` — an **optional** fd. That is not laziness; it is *feature detection*. A group can only hold as many co-scheduled events as the PMU has counters, so when a member won't fit, `perf_event_open` *fails*, and sismo treats that failure as "drop this counter and move on" rather than an error. The caller reads it back exactly that way:

```zig
// src/linux_bpf_capture.zig:530
const fd = openCounter(cpu, ctr.src, group_leader) orelse continue;
if (group_leader == -1) group_leader = fd;
```

`orelse continue` means: if the open returned null, skip this counter and try the next one in the loop. And `if (group_leader == -1) group_leader = fd` is the group-building handshake in two lines — the first event that successfully opens becomes the leader (its fd is remembered), and every subsequent member in the same group is opened *against* that leader fd, joining its co-scheduled set. sismo organizes its counters into two such groups (the comment at `linux_bpf_capture.zig:54` lays them out): group 0 is the Top-Down Level-1 set whose ratios must be exact, group 1 the cache/branch vitals. The *two groups* are multiplexed against each other — that is fine, because nobody divides a group-1 counter by a group-0 one — but *within* a group, membership in one leader keeps the ratios honest. The `@bitCast(rc)` reinterprets the raw `usize` syscall return as a signed `isize` so the `< 0` error check works; we'll meet that cast in depth in [Chapter 11 — The Linux CPU profiler II: the Zig loader](11-bpf-loader-zig.md).

> The one rule of this section: `group_fd = -1` starts a group; any other fd joins one. Members of a group count over the same window (exact ratios); distinct groups are multiplexed against each other (scaled, approximate). When you read a sismo counter snippet, the value of `group_fd` tells you which guarantee you are getting.

---

## 3.5 precise_ip: asking the hardware not to lie

The survey config in §3.2 set one field we skipped: `.precise_ip = 0`. It deserves its own beat, because it is the field that decides whether you can trust *where* a sample says it landed.

Here is the trouble, stated plainly and unpacked fully in [Chapter 4 — Skid, and the hardware that fixes it](04-skid-and-pebs.md). When a counter overflows and the CPU takes the interrupt to record the instruction pointer, the deeply-pipelined out-of-order core has already moved on by some instructions. The recorded IP is *near* the instruction that caused the overflow but not *on* it — an error called **skid**, of tens to hundreds of cycles. For a survey ("roughly where is time going?") that blur washes out. For a question like "*which load* missed the cache?" it is fatal: the blamed instruction is randomly displaced, and the actual faulting address is unavailable.

**`precise_ip`** is the attr field that asks the hardware to fix this — to use its precise-sampling assist (Intel PEBS, AMD IBS) to record an *exact* IP, and, for memory events, the data address too. It is a 2-bit level: `0` = arbitrary skid allowed (the survey default), rising to `2` = "zero skid requested" and `3` = "zero skid required." sismo's `cache` focus preset asks for level 2:

```zig
// src/focus_presets.zig:69
.cache => .{
    .leader = .{ .role = .l3_miss_load },
    .precise_ip = 2,
    .period = 2003,
    .sample_data_addr = true,
},
```

This is the non-null branch of the `focus orelse ...` from §3.2: when you pass `--focus cache`, the sampler stops being a cycles survey and becomes a precise hunt for L3 misses (`MEM_LOAD_RETIRED.L3_MISS`), period 2003 (a prime, far shorter than a million because misses are rare), with `sample_data_addr` requesting the **data linear address** of each missing access. Two fields work together here, and `openSampler` shows the dependency:

```zig
// src/linux_bpf_capture.zig:1210
attr.flags.precise_ip = want;
// ...
if (cfg.sample_data_addr and want > 0) attr.sample_type |= linux.PERF.SAMPLE.ADDR;
```

`precise_ip` lives inside the attr's bit-flags (`attr.flags.precise_ip`). Asking for the data address (`PERF_SAMPLE_ADDR`) is only meaningful when the event is precise — the hardware only fills in the address on the PEBS path — so sismo gates the request on `want > 0`. And there is the unavoidable real-world caveat sismo handles head-on: not every host *has* PEBS. A KVM guest often doesn't, and then a precise open is rejected. So `openSampler` does not give up; it requests the level it wants and, on rejection, *falls back through lower levels as a unit* (the loop at `linux_bpf_capture.zig:1202`), reporting which level actually worked so the UI can keep the skid caveat. That fallback machinery, and what a degraded focus trace looks like, is Chapter 4's job; here the takeaway is the field itself: **`precise_ip` is how you ask the hardware to tell the truth about *where*, and `sample_type |= ADDR` is how you ask it about *what address*.**

---

## 3.6 The mmap ring: a sample stream without a syscall per sample

Two scopes, a group, a period, a precision — the event is fully armed. The last naïve question is the most important: when it overflows, *how do the samples reach me?*

Imagine the obvious design: the kernel calls you back. A signal, or a callback, on every overflow. Three things break. First, *cost* — a profiler at a few thousand samples per second per CPU would take that many interrupts into userspace per second, and the context-switch overhead would perturb the very workload you measure. Second, *re-entrancy* — your "callback" would fire in interrupt-ish context, at an arbitrary point in your own code, with almost nothing safe to do. Third, *back-pressure* — if you fall behind, where do samples queue?

The kernel's answer reuses the "event is a file" idea: you `mmap` the event fd, and the kernel writes fixed-layout sample records into that shared memory as a **ring buffer**. The kernel is the producer, your process is the consumer, and the only coordination is two counters in the buffer's header page — a write head the kernel advances and a read tail you advance. Draining N samples costs *zero* syscalls; you just read shared memory and bump the tail. Overflow records the sample into the ring and returns to the workload. The picture:

```
                 mmap'd region (event fd)
   ┌───────────────────────────────────────────────────┐
   │  page 0: control  │      data pages (ring)         │
   │  ┌─────────────┐  │  ┌──────┬──────┬──────┬─────┐  │
   │  │ data_head ──┼──┼─▶│ rec  │ rec  │ rec  │ ... │  │
   │  │ data_tail ◀─┼──┼──┤(free)│      │      │     │  │
   │  └─────────────┘  │  └──────┴──────┴──────┴─────┘  │
   └───────────────────────────────────────────────────┘
          ▲ kernel writes records, advances data_head (producer)
          ▼ userspace reads records, advances data_tail  (consumer)
              wraps around: a fixed-size circular buffer
```

`data_head` is where the kernel writes next; `data_tail` is how far userspace has consumed. The gap between them is unread samples; when they meet, the ring is empty; if the kernel laps the reader, samples are *dropped* (and counted — the back-pressure answer is lose data, never block the workload). This is the same producer/consumer-over-shared-memory shape you'll meet again in Perfetto's service ([Chapter 8 — Flame graphs and the Perfetto trace](08-flamegraphs-and-perfetto.md)) and in sismo's lock-free heap ring ([Chapter 14 — Heap profiling](14-heap-profiling.md)): internalize "ring + head/tail in shared memory, no syscall on the hot path" and you've internalized half of how fast tracers move data.

There is a twist in sismo worth flagging now so it doesn't surprise you later. sismo's *counter* events are read by a BPF program, not by mmap; its *sample* stream does flow through a ring, but a **BPF ring buffer** rather than the raw perf mmap ring. When the sampler overflows, sismo's on-overflow code is a BPF program (`on_tick`) that assembles a richer record — kernel stack, user stack, counter deltas, data address — and submits it into a BPF ringbuf map, which the Zig loader drains on a worker thread. The mechanism is the same producer/consumer ring; the producer is sismo's own in-kernel code rather than the perf subsystem's fixed record writer. *Why* sismo interposes a BPF program between the overflow and the ring — what that buys over the raw perf records — is the entire subject of [Chapter 5 — eBPF from zero](05-ebpf-from-zero.md) and the programs themselves are [Chapter 10 — The Linux CPU profiler I: the BPF programs](10-bpf-programs.md). For this chapter, hold the shape: **`perf_event_open` arms the event; a ring buffer in shared memory carries its output; nobody takes a syscall per sample.**

---

## 3.7 What you now know

- **`perf_event_open(2)`** is the single syscall behind all of this: hand the kernel a description, get back a **file descriptor**; the counter is then a *file* you `read`, `ioctl`, `mmap`, and `close`.
- **`perf_event_attr`** carries the *what/how*: **`type`** + **`config`** select the event (portable `HARDWARE` enum or a `RAW` model code — sismo's `Src` tagged union), **`sample_period`** vs **`sample_freq`** select the rate (sismo uses a fixed, prime *period* like `1_000_003` for an even denominator), and **`precise_ip`** + `sample_type |= ADDR` ask the hardware for an exact IP and the **data linear address**.
- The syscall's **`pid`**/**`cpu`** arguments set the **scope** — per-thread, per-CPU, or system-wide; sismo opens the widest (system-wide per-CPU, `pid=-1`) and filters to the target *subtree* in the kernel rather than using the attr's **`inherit`** flag.
- **`group_fd`** builds **event groups**: a leader (`-1`) plus joiners that the kernel co-schedules as a unit, so within-group ratios are exact while distinct groups are multiplexed and scaled.
- Samples leave the kernel through an **mmap ring buffer** — producer/consumer over shared memory with a head/tail, no syscall per sample, drop-on-overrun back-pressure — and sismo routes its richer records through a BPF ring of the same shape.

The event is armed and the IP is recorded — but §3.5 admitted the recorded IP is *wrong*, off by some instructions, unless the hardware helps. The next chapter is that admission in full: what skid is, why an out-of-order pipeline causes it, and how PEBS and IBS make the sampled address exact.

[« Chapter 2 — The machine's fitness tracker: the PMU](02-the-pmu.md)  ·  [Chapter 4 — Skid, and the hardware that fixes it (PEBS/IBS) »](04-skid-and-pebs.md)
