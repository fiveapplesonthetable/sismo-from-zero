# Chapter 2 — The machine's fitness tracker: the PMU

*Prerequisite: [Chapter 1 — What a profiler is](01-what-a-profiler-is.md). You now know that sampling works because interrupting a program N times a second turns time into a histogram — but we waved a hand at the part that fires the interrupt. This chapter delivers the hardware underneath: the **PMU**, the handful of **counters** it exposes, the small zoo of **events** they can be told to count, and the two tricks — **multiplexing** and **scaling** — that let a profiler pretend it has more counters than the silicon does. The central tension: you want to measure six things at once, and the chip can only measure four.*

Code citations in this chapter are against sismo's tree at the time of writing — the fork at `github.com/fiveapplesonthetable/sismo`, here checked out at `/home/zim/dev/sismo-test/sismo`. We touch only a small slice of sismo here: a comptime table in `src/linux_bpf_capture.zig`, a generated table in `src/gen/pmu_events.zig`, and one scaling routine in `src/c/sismo_bpf/sched.bpf.c`. The machinery that *opens* these counters is Chapter 3's; the machinery that *reads* them in the kernel is Chapter 10's. Here we only meet the hardware and the names sismo gives it.

---

## 2.1 Where does the interrupt come from?

Recall the bargain from Chapter 1: a sampling profiler interrupts the running program at a fixed rate, records the instruction pointer plus a stack, and lets the law of large numbers turn those snapshots into a time distribution. We treated the interrupt as a given. But *something* has to fire it, and the choice of that something is not cosmetic — it decides what "a sample" even means.

The obvious answer is a timer: ask the OS to poke you every 10 ms. That works, and sismo's macOS CPU path does exactly this (Chapter 13). But a timer measures *wall-clock time*, and Chapter 1 already drew the line between wall-clock and CPU time. A timer-driven sample can land while your thread is descheduled, asleep, or waiting on a lock — it tells you the clock advanced, not that *your code ran*.

The better clock is the CPU's own. Modern processors carry a dedicated block of hardware whose job is to count microarchitectural happenings — cycles spent, instructions retired, cache lines missed — as the pipeline executes them. This block is the **Performance Monitoring Unit**, the **PMU**: the machine's built-in fitness tracker, a set of pedometers wired into the execution units, ticking only when the core is actually doing the thing being counted. Each pedometer is a hardware register called a **Performance Monitoring Counter**, a **PMC**.

Here is the move that makes the PMU a *sampling* device rather than a tallying one: program a PMC to fire an interrupt when it *overflows* — counts past a configured threshold — and you have a clock that ticks in units of work, not time. Set the threshold to a million cycles and you get an interrupt every million cycles of actual execution, never while the thread is parked. That is the interrupt source Chapter 1 hand-waved, and it is why hardware-counter sampling is the gold standard for on-CPU profiling: the clock and the workload are the *same physical thing*.

> Note: counting "instructions retired" and not "instructions issued" matters. A modern out-of-order core speculatively executes instructions it later throws away; *retired* means the instruction actually committed its results. PMU events are almost always defined on retirement, so a busy speculator doesn't inflate your counts. This same out-of-order execution is what makes the sampled address slightly wrong — the subject of [Chapter 4 — Skid, and the hardware that fixes it](04-skid-and-pebs.md).

## 2.2 Two ways to use a counter: counting vs sampling

A single PMC supports two operating modes, and the distinction runs through the whole rest of the book, so pin it down now.

In **counting mode** you arm a counter, let the workload run, and read the accumulated total. "How many cache misses did this benchmark take?" is a counting question — you don't care *where* they happened, only the sum. It's cheap and exact: no interrupts, just a register read.

In **sampling mode** you program the counter with an overflow threshold — a **sample period** — so that every N events it raises an interrupt and the kernel snapshots machine state (instruction pointer, stack, registers). "*Where* are my cache misses?" is a sampling question, answered by sampling *on the cache-miss event*: the histogram of sampled addresses, weighted by the period, is your spatial map of where the misses live.

sismo uses *both at once* — the design idea worth internalizing early. It runs one counter in sampling mode — the **leader**, whose overflow drives the interrupt — and a group of others in counting mode as **followers**. When the leader overflows and the profiler wakes up, it reads the followers too. So every sample carries not just "here is a stack" but "here is a stack, and since the last sample this thread retired X instructions, took Y cache misses, mispredicted Z branches." The leader gives you *where*; the followers give you *what was going on there*. sismo's default leader is plain CPU cycles; its period is in §2.5.

## 2.3 Events: the menu the PMU counts from

A PMC is generic hardware — it doesn't *know* what a cache miss is. You program it with an **event** selector, and the event decides what the pedometer ticks on. The events you'll meet constantly:

| Event | What it counts | Why you care |
|---|---|---|
| **cycles** | core clock cycles the thread was unhalted | the denominator for almost everything; the default sampling clock |
| **instructions** | instructions retired | numerator of **IPC** = instructions ÷ cycles, the headline efficiency number |
| **cache-misses** | last-level cache misses | memory-bound code; pairs with the data-address trick of Chapter 4 |
| **branch-misses** | mispredicted branches | control-flow-bound code; pipeline flushes |

Two of these — cycles and instructions — together give **IPC**, *instructions per cycle*. A core that retires four instructions per cycle is humming; one stuck below one is stalled, and the question becomes *stalled on what?* — which is exactly what cache-misses and branch-misses begin to answer. This is why sismo doesn't sample a bare cycle counter and call it done: a stack of samples tells you *where* the cycles went, but the follower counts tell you *why* those cycles were slow.

You can see sismo's exact menu as a Zig table. On x86 this is only a *fallback* (the real list is resolved at runtime — §2.4), but it's the clearest statement of intent:

```zig
// src/linux_bpf_capture.zig:80
else => &[_]Counter{
    .{ .group = 0, .src = .{ .hw = .CPU_CYCLES }, .name = "cpu-cycles" },
    .{ .group = 0, .src = .{ .hw = .INSTRUCTIONS }, .name = "instructions" },
    .{ .group = 0, .src = .{ .hw = .STALLED_CYCLES_FRONTEND }, .name = "stalled-cycles-frontend" },
    .{ .group = 0, .src = .{ .hw = .STALLED_CYCLES_BACKEND }, .name = "stalled-cycles-backend" },
    .{ .group = 1, .src = .{ .hw = .CACHE_MISSES }, .name = "cache-misses" },
    .{ .group = 1, .src = .{ .hw = .BRANCH_MISSES }, .name = "branch-misses" },
},
```

Read it as a list of `Counter` records, each naming a hardware source and a stable string the trace will carry. The `.src` field is a `union(enum)` — a **tagged union**, Zig's way of saying "this is *either* a generic perf event *or* a raw PMU code, and the tag remembers which":

```zig
// src/linux_bpf_capture.zig:49
const Src = union(enum) {
    hw: linux.PERF.COUNT.HW,
    raw: u32,
};
```

The `.hw` variant names a *generic* event from the kernel's portable enumeration — `CPU_CYCLES`, `INSTRUCTIONS` — that the kernel maps to whatever raw code this chip actually uses. The `.raw` variant is an escape hatch: a literal hardware event code for things the generic enum doesn't cover. We'll return to tagged unions as a Zig construct in [Chapter 11 — The Linux CPU profiler II: the Zig loader](11-bpf-loader-zig.md); here the point is just that sismo's counter list is *data*, six small records, not buried logic.

### Why six and not one

The naïve design is "just sample cycles." It would work — you'd get a flame graph. But you'd have no way to tell a function that's slow because it does a lot of work from one that's slow because every memory access misses cache. The first wants a better algorithm; the second wants a better data layout. Same width on the flame graph, opposite fix. The follower counters are what let a single sample distinguish them — and that is why sismo carries a *group*, not a counter.

## 2.4 Generic events vs raw codes: the table that's generated, not decreed

So why is the x86 table above only a *fallback*? Because "cache-misses" is not one thing — what counts as a last-level-cache miss is encoded differently on a 2009 Nehalem than on a 2021 Golden Cove, and the kernel's *generic* mapping is sometimes coarse or wrong. To get the *right* raw event code, you have to know the exact CPU model.

This is "derived, not decreed" applied to hardware. sismo doesn't hardcode "cache-misses = 0x412e and hope." It carries a generated table — produced from Intel's published perfmon database — keyed by CPU model, and at runtime reads **CPUID** (the x86 instruction reporting family/model/stepping) to look itself up:

```zig
// src/gen/pmu_events.zig:31
pub const MODELS = [_]Model{
    .{ .family = 6, .model = 26, .steppings = &[_]u8{}, .core = "", .events = &.{
        .{ .role = .cycles, .config = 0x3c, .name = "CPU_CLK_UNHALTED.THREAD_P" },
        .{ .role = .instructions, .config = 0x1c0, .name = "INST_RETIRED.ANY_P" },
        .{ .role = .retired, .config = 0x2c2, .name = "UOPS_RETIRED.RETIRE_SLOTS" },
        .{ .role = .cache_miss, .config = 0x412e, .name = "LONGEST_LAT_CACHE.MISS" },
    } },
    // ... one row per Intel model ...
```

Each `Event` pairs a **role** — sismo's stable, model-independent name for "the thing that plays the cycles part" — with the `config`, the raw hardware code *for this specific model*, and the official Intel mnemonic. The selection logic reads CPUID, finds the matching row, and builds the live counter list from it:

```zig
// src/linux_bpf_capture.zig:238
fn selectCounters(buf: *[c.SISMO_MAX_COUNTERS]Counter) []const Counter {
    if (vmSlotsHackCounters()) |list| return list; // TEMPORARY — see hack above.
    if (builtin.cpu.arch == .x86_64) {
        if (countersFromTable(buf)) |list| return list;
    }
    return COUNTERS;
}
```

Read it top to bottom: try a VM workaround, else on x86 try the CPUID-matched table, else fall back to the comptime generic list from §2.3. The `?[]const Counter` return of `countersFromTable` is an **optional** — `null` when this CPU model isn't in the table — and `if (...) |list|` unwraps it (optionals get their proper Zig treatment in Chapter 11). The role indirection is what lets the *trace* always say `cpu-cycles` regardless of whether the underlying code was `0x3c` on one chip or something else on another (`roleName`, `linux_bpf_capture.zig:96`). The trace's vocabulary is stable; the hardware codes are derived per machine.

> Note: that `vmSlotsHackCounters()` call, and the comment screaming `TEMPORARY HACK` a few lines up (`linux_bpf_capture.zig:234`), are real. Virtual machines lie about their PMU — they expose a CPUID that promises counters the hypervisor doesn't actually virtualize. sismo special-cases one such model. This is a recurring theme: KVM guests are where PMU features go to misbehave, and [Chapter 4](04-skid-and-pebs.md) tells the rest of that story.

## 2.5 The leader's period: derived, not decreed

The sampling leader needs a period — overflow after how many events? Pick it too small and the interrupt storm perturbs the workload (Chapter 1's "the guard who checks every two seconds disrupts the building"); too large and you starve the histogram. sismo's survey leader is cycles with this period:

```zig
// src/linux_bpf_capture.zig:1167
.period = 1_000_003,
```

That's roughly one sample per million cycles — on a 3 GHz core, on the order of a few thousand samples per second per busy CPU. Why the odd `1_000_003` and not a round `1_000_000`? Same reason Chapter 1's idiomatic sampling rate was **99 Hz** and not 100: a round period risks **lock-step aliasing** with periodic activity in the workload (a 1 ms timer loop, a per-frame task) and a *prime* period breaks that correlation, so the sampler doesn't keep catching the program at the same phase of some cycle. The constant is chosen to be coprime with anything the workload is likely to do — derived from the same anti-aliasing logic, not a magic round number.

A **focus** trace — sismo's name for "sample *on* a specific microarchitectural event instead of cycles" — overrides this leader entirely, swapping in (say) the L3-miss event with a much smaller, density-tuned period. That mechanism, and the PEBS precision it needs, is [Chapter 4](04-skid-and-pebs.md). Here, note only that the leader's period is a knob, and sismo picks it deliberately.

## 2.6 The problem the rest of the chapter exists for: too many events, too few counters

Now the central tension. sismo's counter list wants six events. How many PMCs does the silicon actually have?

Fewer than you'd hope. A core carries a small set of **fixed counters** — hardwired to specific events (cycles, instructions, reference cycles), not reprogrammable, essentially free — plus a handful of **programmable counters** that *can* be aimed at any supported event. "A handful" is microarchitecture-specific: commonly four programmable counters per logical core when hyperthreading is on, up to eight when it isn't. Call it four to be safe.

So you have four programmable slots and you want to measure six events. Something has to give. The naïve designs each break:

1. **"Just pick four events and drop the rest."** Now you can't compute both IPC *and* a cache-miss rate *and* a branch-miss rate in one run. You'd have to run the workload three times with different counter sets — and a real workload is never bit-for-bit identical across runs, so the numbers won't compose.
2. **"Run the workload N times, once per counter set, and stitch."** Same problem, formalized: you've turned one measurement into N, each on a slightly different execution. The IPC from run 1 and the cache misses from run 2 describe *different runs of the program*.

The kernel's actual answer is the third option, a beautiful cheat: **counter multiplexing**. Ask for more events than there are counters, and the kernel *time-shares* the physical PMCs — runs your first four events for a slice of a tick, swaps in the next two for the following slice, rotates, repeats. Round-robin, fast enough that over a measurement window every event gets some fraction of the time on real hardware.

But a multiplexed counter only ran for *part* of the window. If event E was on the PMU for 50 ms out of a 100 ms interval and counted 1,000 misses, the honest full-interval estimate is **2,000**. So multiplexing comes with a correction, **scaling**:

```
final_count = raw_count × (time_enabled / time_running)
```

where `time_enabled` is how long the event was *scheduled* (the whole window) and `time_running` is how long it actually held a physical counter. When nothing was multiplexed, `enabled == running`, the ratio is 1, and the raw count passes through untouched. When the event got time-sliced, the ratio is the scale-up factor. This is an *estimate* — it assumes the event's rate was uniform across the window, which it usually isn't exactly — and that approximation is the price you pay for measuring more events than you have counters.

### Multiplexing on a timeline

Picture four physical counters, A through D, and six requested events. Group them so the events that must be read *together* (cycles and instructions, so their ratio is exact) never get split apart, and let the rest rotate through the spare slots:

```
                      ── one measurement window ──►
physical
counter
        ┌──────────────┬──────────────┬──────────────┬──────────────┐
   A    │   cycles     │   cycles     │   cycles     │   cycles     │   (always on)
        ├──────────────┼──────────────┼──────────────┼──────────────┤
   B    │ instructions │ instructions │ instructions │ instructions │   (always on)
        ├──────────────┼──────────────┼──────────────┼──────────────┤
   C    │ cache-miss   │ branch-miss  │ cache-miss   │ branch-miss  │   ◄─ time-shared
        ├──────────────┼──────────────┼──────────────┼──────────────┤
   D    │ stall-front  │ stall-back   │ stall-front  │ stall-back   │   ◄─ time-shared
        └──────────────┴──────────────┴──────────────┴──────────────┘
          tick 0         tick 1         tick 2         tick 3
                            ▲
                            │  cache-miss ran on C for 2 of 4 ticks:
                            │  time_running ≈ ½ time_enabled
                            ▼
          final = raw × (enabled / running) ≈ raw × 2   ← scaling
```

cycles and instructions own fixed-feeling slots so IPC is always exact; the four "extra" events rotate through C and D, each present half the time, each scaled back up by ~2× at read time. The estimate is good when each event's rate is steady, shakier when it spikes — which is the inherent, accepted cost of asking the hardware for more than it has.

## 2.7 Where this lives in sismo: groups, and scaling in the kernel

sismo encodes the grouping discipline directly. Look back at the counter table in §2.3: every record carries a `group` field. **Group 0** is the set that must be co-scheduled so its ratios are exact — on x86 that's the cycles/instructions/stall split; on aarch64 it's the architectural Top-Down breakdown. **Group 1** carries the cache/branch vitals that can tolerate being time-shared. The table's own doc comment says it plainly:

```zig
// src/linux_bpf_capture.zig:54
/// Candidate PMU counters, organised into multiplexed groups. Group 0 is the
/// Top-Down Level-1 set — co-scheduled so its ratios are exact within the
/// group; group 1 carries the cache/branch vitals. When the two groups together
/// exceed the PMU's counter count the kernel time-shares them, and read_advance
/// (BPF) scales each interval back to a full-period estimate.
```

Two facts fall out of that comment. First, "any member the PMU can't co-schedule fails to open and is dropped" — **feature detection by attempt**: sismo tries to open each follower, and if the hardware can't fit it alongside the others, the open fails and the counter is dropped rather than corrupting the group (the iteration is in `Capture.init`, `linux_bpf_capture.zig:515`; the opening itself is Chapter 3). Second — the through-line of this chapter — the *scaling* the comment promises is not done in Zig. It's done in the kernel, inside the BPF program, every time a counter is read.

Here is that scaling, in the BPF C, reading off the formula from §2.6 line for line:

```c
// src/c/sismo_bpf/sched.bpf.c:208
__u64 scaled = dcount;
if (drun > 0 && den > drun) {
  __u64 max_den = drun * 8;
  if (den > max_den)
    den = max_den;
  scaled = dcount * den / drun;
}
dc->v[s] = scaled;
```

`dcount` is the raw delta since the last read; `den` is the change in `time_enabled`, `drun` the change in `time_running`. The condition `drun > 0 && den > drun` is exactly "this event was multiplexed off for part of the interval" — enabled outran running. When it holds, `scaled = dcount * den / drun` is `raw × enabled/running`, the formula verbatim. The `max_den = drun * 8` clamp is the honest engineering caveat: an event that held a counter for only a sliver of the interval produces a wild `enabled/running` ratio that would blow the estimate up by orders of magnitude (and risk overflowing the multiply), so sismo caps the scale-up at 8×. When `drun == 0` or `den == drun`, the branch is skipped and the raw delta passes straight through — no multiplexing, no correction.

You don't need to follow the surrounding BPF plumbing yet — `bpf_perf_event_read_value`, the per-CPU `last_pe` map, the `read_advance` loop are all [Chapter 10 — The Linux CPU profiler I: the BPF programs](10-bpf-programs.md). The single thing to carry forward is that the abstract multiplexing-and-scaling story of §2.6 is not an abstraction in sismo. It's nine lines of kernel code, run on every counter read, turning a time-shared raw count back into a full-window estimate.

> **The one rule for this chapter:** *a counter you read is only as trustworthy as `time_running / time_enabled`.* When that ratio is 1, the number is hardware truth. When it's well below 1, the number is an estimate scaled up from a fraction of the window — fine for proportions, suspect for precise absolutes. Every follower count in a sismo trace already has this correction baked in; the ratio is why the trace can carry six events on four counters at all.

## 2.8 What you now know

- The **PMU** (Performance Monitoring Unit) is the CPU's built-in counting hardware; each **PMC** (Performance Monitoring Counter) is a register that ticks on a chosen microarchitectural event.
- Counters come as a few **fixed** (hardwired: cycles, instructions, ref-cycles) plus a **handful of programmable** ones — commonly four, up to eight — that can be aimed at any supported **event**.
- The common events: **cycles**, **instructions** (their ratio is **IPC**), **cache-misses**, **branch-misses** — the *where* counter plus the *why* counters.
- A counter runs in **counting mode** (read the total) or **sampling mode** (overflow after a **sample period** raises an interrupt). sismo runs one **leader** in sampling mode and a group of **followers** in counting mode, so every sample carries a stack *and* the counts that explain it.
- Event codes are **derived, not decreed**: sismo reads **CPUID** and looks up the raw `config` in a generated per-model table (`pmu_events.zig`), keeping the trace's names stable across hardware via a **role** indirection.
- When you request more events than there are counters, the kernel **multiplexes** them — time-shares the physical PMCs — and **scales** each back up by `enabled/running` to estimate a full-window count. sismo does that scaling in nine lines of BPF (`sched.bpf.c:208`), clamped at 8×, organizing its counters into **groups** so the ratios that must be exact never get split.

You've met the hardware and the names sismo gives it — but we've quietly assumed the kernel will hand you these counters when you ask. *How* you ask is a single, sprawling, famously intimidating syscall, and getting its config struct right is the difference between a working profiler and `EINVAL`.

[« Chapter 1 — What a profiler is](01-what-a-profiler-is.md)  ·  [Chapter 3 — perf_event_open, the one syscall »](03-perf-event-open.md)
