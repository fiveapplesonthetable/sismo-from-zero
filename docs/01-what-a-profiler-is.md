# Chapter 1 — What a profiler is

*Prerequisite: none. You can read code; you've never built a profiler. By the end you'll know the one trick every CPU profiler turns on — **sampling** — why the obvious alternatives fail, why a fistful of random snapshots is enough to recover where a program spent its time, and the vocabulary (on-CPU vs off-CPU, wall vs CPU time) you'll need for the next eighteen chapters.*

This book takes one real profiler apart line by line. That profiler is **sismo** — a cross-platform CPU/heap/scheduling profiler written in **Zig 0.16** that records into a Perfetto trace. Its source lives at `/home/zim/dev/sismo-test/sismo`; every code citation in this book is a `file:line` against that tree. This chapter has almost no sismo code in it — it's the conceptual floor everything else stands on — but it ends with your first taste of Zig, read out of a real file you'll meet again and again.

A profiler is a structured lie about where your program spent its time — and the whole game is making the lie cheap enough to be true.

---

## 1.1 The question, and the two naïve answers

You have a program. It's too slow. You want to know *which code* is eating the time — not "the parser feels slow," but "37% of wall time is in `parse_token`, and 31% of *that* is one `memcpy`." That number, attributed to a function, is what a **profiler** produces. The discipline of producing it is **profiling**.

There are exactly two obvious ways to get that number, and a beginner reaches for one of them within a minute. Both are instructive precisely because of *how* they break.

### Naïve answer one: instrument every function

Wrap every function entry and exit with a timestamp. On the way in, record `now()`; on the way out, subtract and add the delta to that function's running total. This is **instrumentation** — you insert measurement *at specific points* in the code (function boundaries, allocation sites, lock acquisitions). It is the turnstile model: a counter on every door, so you know exactly how many people walked through each one.

It is also exact, and exactness is the trap. Three things break:

1. **Overhead swamps the signal.** A function that does ten instructions, called ten million times, now does ten instructions *plus two timestamp reads and two additions* ten million times. You have multiplied the cost of your hottest code. The profile you measure is no longer the program you were trying to measure.
2. **It perturbs exactly the code you care about.** The overhead is proportional to *call frequency*, and the hottest paths are the most-called — so instrumentation taxes the hot paths hardest. The profiler's weight lands precisely where you're looking, distorting the very ratios you came to read. This is the **observer effect**, and instrumentation maximizes it.
3. **It can't see what isn't a function.** Inlined code has no entry/exit to wrap — the compiler dissolved the boundary at `-O2`. Time spent in a leaf you didn't instrument (a library, a syscall, the kernel) is invisible or misattributed. You only measure the doors you thought to put turnstiles on.

Instrumentation has its place — it's *exact*, and for coarse, infrequent events (allocations, RPC boundaries) the overhead is negligible and the precision is gold. sismo's heap profiler (Chapter 14, [Heap profiling](14-heap-profiling.md)) instruments `malloc`. But for "where do the CPU cycles go," instrumenting every function is a cure that kills the patient.

### Naïve answer two: poll /proc in a loop

If instrumentation is too invasive, go the other way — stay outside the program entirely. Spin a loop that reads `/proc/<pid>/stat` (or `task_for_pid` on macOS) over and over and watches the numbers move. Cheap, external, no recompile.

It tells you *almost nothing useful*. `/proc/<pid>/stat` reports aggregate counters — total user time, total system time, how much memory is mapped. It can tell you the process burned 4.2 seconds of CPU. It cannot tell you *in which function*, because by the time your loop reads the file, the program has already run millions of instructions across thousands of call sites and collapsed all of it into one integer. You learn the program is busy. You already knew that.

The gap between these two failures is the shape of the real answer. Instrumentation knows *where* but is too expensive to run on hot code. Polling is cheap but only knows *how much*. What you want is the cheapness of standing outside the program with the location-awareness of being inside it — and the bridge between them is to stop measuring *everything* and start measuring a *random sample*.

---

## 1.2 Sampling: the guard with a clipboard

Replace the turnstile-on-every-door with a single guard who walks the building on a timer. Every so often — say a hundred times a second — the guard freezes, writes down *exactly which room each person is standing in right now*, and moves on. The guard never counts a single door-crossing. Yet after a few minutes, tally the clipboard: the room that appears on the most lines is, with high confidence, the room where people spend the most time.

That is **sampling**, and it is how essentially every production CPU profiler works. At a fixed rate, something interrupts the program, records the current **instruction pointer** (the address of the instruction about to execute) and the **call stack** (the chain of callers that got there), and lets the program continue. It never touches the program between samples. The hot functions are simply the ones that show up under the most samples.

The clipboard tally is a **profile**. Read it as a distribution: the fraction of samples landing in a function *estimates the fraction of time the program spent there*. Nothing was timed. Time was *inferred* from the density of random snapshots. This is **statistical profiling**, and it is the whole conceptual engine of this book.

Now compare the two approaches head-on, because the trade is the heart of profiling:

| | **Instrumentation** | **Sampling** |
|---|---|---|
| What it measures | every event, exactly | a random subset of "what's running now" |
| Overhead | ∝ event frequency (taxes hot paths most) | ∝ sample rate (fixed, tunable, independent of the program) |
| Observer effect | high — heaviest where you're looking | low and *uniform* |
| Inlined / library / kernel code | invisible unless instrumented | visible — it's just an address you sampled |
| Result quality | exact counts | statistical estimate (error shrinks with samples) |
| Best for | coarse events: allocations, RPCs, locks | "where do the cycles go" |

The decisive row is overhead. Instrumentation's cost is set by *your program* — how often it calls things. Sampling's cost is set by *you* — the sample rate, a dial you turn. Sample at 99 Hz and the overhead is a rounding error no matter how hot the loop. *That* is what makes the lie cheap.

---

## 1.3 Why a handful of random snapshots is enough

Sampling sounds like it shouldn't work. You're throwing away virtually every instant the program executes — at 99 Hz on a program running billions of instructions per second, you keep one snapshot out of tens of millions. The obvious objection: *how can one-in-ten-million possibly be representative?*

It's the same reason a political poll of 1,000 people predicts an election of millions. You don't need to ask everyone; you need a *random, unbiased* sample, and statistics does the rest. Each sample is an independent draw from the distribution "what is the CPU running right now." If a function truly occupies 30% of the program's time, then each snapshot has a 30% chance of landing in it — and over many snapshots, the fraction that land there converges to 30%.

The key fact — and the reason you can *trust* a profile — is how the error shrinks. For a function that occupies a fraction *p* of the time, after *N* samples the count you observe has a standard error that scales like **√(N·p)** in absolute terms, which means the *relative* error on your estimate of *p* falls off like **1/√N**. Read that off concretely: gather 100 samples in a hot function and your estimate of its share is good to roughly ±10% relative; gather 10,000 and it's good to ±1%. (The capstone in Chapter 17, [One sample, end to end](17-one-sample-end-to-end.md), works a real trace with **68,034** samples — at that count the dominant frames are pinned down tightly.)

Two consequences fall straight out of the √N law, and both are load-bearing:

- **Rare functions are noisy; you don't care.** A function that's 0.1% of the time might show up 5 times or 15 times in a short run — a huge relative swing. But it's 0.1% of your time. Sampling is *self-prioritizing*: it spends its statistical accuracy exactly on the functions that matter, because those are the ones it samples most.
- **Longer runs and higher rates both buy accuracy, at a cost.** Double the duration *or* double the sample rate and you roughly halve the relative error (×√2). Rate costs overhead; duration costs wall-clock. Profiling is the art of buying enough samples to trust the wide bars without paying for precision on bars too thin to matter.

### Why 99 Hz and not 100

Profilers love oddly specific rates — 99 Hz, 49 Hz, sismo's survey period of **1,000,003** events (Chapter 3, [perf_event_open, the one syscall](03-perf-event-open.md)). The reason is **lock-step**. If you sample at exactly 100 Hz and some periodic activity in the system — a timer interrupt, a frame loop, a heartbeat thread — *also* runs at 100 Hz or a clean divisor of it, your samples can land on the same phase of that cycle every single time. You'd systematically over- or under-count it, and no amount of extra samples fixes a *biased* sampler. Nudging the rate to a nearby prime-ish number (99, or a prime like 1,000,003) breaks the resonance: your samples drift across every phase of any periodic activity, restoring the unbiased random draw the statistics assumed. This is **Brendan Gregg's 99-Hz idiom**, and you'll see sismo apply the same instinct to its sampling *period* in counted events rather than to a frequency in hertz.

> The litmus test for this chapter: by the end of the book, Brendan Gregg's "CPU Flame Graphs" write-up and the `perf_event_open(2)` man page should read like documentation for machinery you already understand. The √N law and the 99-Hz idiom are the first two pieces of that machinery.

---

## 1.4 On-CPU, off-CPU, and which clock you're reading

There's a hole in everything above, and a sharp reader has already found it. A timer-driven sampler can only photograph a thread *while it is running on a CPU*. The instant a thread blocks — waiting on a disk read, a network packet, a contended lock — it is taken off the CPU entirely. The timer interrupt that drives sampling fires on a CPU running *some other* thread. Your blocked thread is, to the sampler, *invisible*. It contributes zero samples while it waits.

So sampling answers a precise and *narrow* question: **on-CPU profiling** — of the threads burning CPU right now, which code are they in. This is the right tool when your program is **CPU-bound** (pegging cores, the fans are loud). It is exactly the *wrong* tool when your program is slow because it's *waiting* — and a great many slow programs are waiting, not computing.

The complement is **off-CPU profiling**: accounting for the time a thread spends *not* running, and *why* — blocked on I/O, on a lock, on a sleep. You cannot get this from a timer, because the whole point is that the thread isn't there to interrupt. You get it instead by watching the **scheduler**: every time the kernel takes a thread off a CPU or puts one back on, it emits a context-switch event. Subscribe to those events and you can reconstruct, for every thread, exactly when it ran and when it slept — and tag each sleep with the stack that went to sleep. sismo does precisely this; on Linux it taps the kernel's `sched_switch` tracepoint, the subject of Chapter 6, [ftrace and the scheduler timeline](06-ftrace-and-scheduling.md).

This split rests on a distinction in *which clock you're measuring*, and confusing the two will mislead you for an entire investigation:

- **Wall-clock time** (a.k.a. real time, elapsed time) — the clock on the wall. It counts every second the program existed, *including* every second it sat blocked doing nothing. A program that sleeps for an hour took an hour of wall time.
- **CPU time** — seconds of actual CPU execution: cycles the processor genuinely retired on your behalf. The sleeping program used essentially *zero* CPU time during its hour-long nap.

A timer sampler measures CPU time (it can only fire while you're on a CPU). The scheduler timeline reconstructs wall time and lets you split it into on-CPU and off-CPU. When wall time hugely exceeds CPU time, your bottleneck is *waiting*, and an on-CPU flame graph will look maddeningly empty — the work is happening in the gaps the sampler can't see. Knowing which clock you're reading tells you which tool to reach for.

This is why sismo isn't *just* a CPU sampler. It records three data sources into one trace: CPU samples (on-CPU, this chapter's machinery), the scheduler timeline (off-CPU and wall-clock reconstruction, Chapter 6), and the heap (allocation profiling, Chapter 14) — three lenses on the same run, which is what it takes to answer "why is this slow" in general rather than only "where do the cycles go."

---

## 1.5 The guinea pig: meeting sismo and its workload

Concepts need something to bite on. The running example for the rest of this book is sismo, and the thing sismo profiles in its own tests is a small, deliberately-shaped program called **`sample-target`** — a workload built so that a finished trace is *legible by eye*. It's also, conveniently, the gentlest Zig in the whole codebase, so we'll use it as your first Zig primer.

`sample-target` runs three threads, each with a personality, so the three show up as visibly different shapes in the trace:

```zig
// src/sample_target.zig:4-11 (doc comment)
//!   - `busyWorker`  — tight arithmetic loop + periodic malloc; near-
//!                     100% CPU.
//!   - `sleepyWorker` — short bursts of work between 2 ms sleeps.
//!   - `sdkWorker`   — emits TrackEvent slices via Perfetto's stock
//!                     SDK so the trace exercises `track_event` too.
```

Map those onto §1.4 and the trace reads itself: `busyWorker` is the **on-CPU** case (it pegs a core, so the sampler showers it with samples); `sleepyWorker` is the **off-CPU** case (it spends most of its wall time asleep, so it's nearly invisible to the sampler but lights up the scheduler timeline); `sdkWorker` exercises Perfetto's own tracing path (Chapter 8, [Flame graphs and the Perfetto trace](08-flamegraphs-and-perfetto.md)). One program, all three of this chapter's distinctions, on purpose.

### Your first Zig, read top to bottom

Zig is a small language, and a beginner can read most of it on sight. A few load-bearing pieces, pulled from `sample_target.zig`:

```zig
// src/sample_target.zig:19-23
const std = @import("std");

const c = @cImport({
    @cInclude("src/c/sample_target_sdk.h");
});
```

`@import("std")` pulls in the standard library and binds it to the constant `std`. `@import` and `@cImport` are **builtins** — compiler intrinsics, spelled with a leading `@`, that run *at compile time*. `@cImport`/`@cInclude` is Zig's headline trick: it ingests a C header and exposes its declarations as ordinary Zig, here under `c`. Zig speaks C natively, with no binding-generator in between — a fact sismo leans on hard, since it stitches together C (the BPF program), C++ (the Perfetto SDK), and Rust (the unwinder), all through this mechanism. We'll meet `@cImport` doing real work in Chapter 11, [The Linux CPU profiler II: the Zig loader](11-bpf-loader-zig.md).

The worker threads are plain `fn`s taking a stop flag and looping until told to quit:

```zig
// src/sample_target.zig:50-56
fn busyWorker(stop: *std.atomic.Value(bool)) void {
    var x: u64 = 0;
    var iter: u32 = 0;
    while (!stop.load(.monotonic)) {
        var i: u32 = 0;
        while (i < 1024) : (i += 1) x = x *% 2654435761 +% i;
        std.mem.doNotOptimizeAway(&x);
```

Three Zig points in five lines. `*std.atomic.Value(bool)` is a **pointer** (`*T`) to a thread-safe boolean read with `.load(.monotonic)` — the `.monotonic` names a **memory ordering**, the cheapest one, all this flag needs; orderings become a deep topic in Chapter 14. `u64`/`u32` are explicit fixed-width integers — Zig has no implicit `int`. And `*%` and `+%` are **wrapping** arithmetic: ordinary `*`/`+` would *panic* on overflow in a safe build (overflow is a bug Zig refuses to paper over), so when you genuinely want modular wrap-around — as this hash-like loop does — you ask for it explicitly with the `%` suffix. The `while (i < 1024) : (i += 1)` form puts the loop's *continue expression* after the colon, Zig's tidy substitute for C's three-part `for`. And `doNotOptimizeAway` exists to stop the optimizer from deleting the whole loop once it notices nothing reads `x` — without it there'd be no CPU work to profile.

The `switch` over allocation sizes shows Zig's `switch` as an *expression* that yields a value:

```zig
// src/sample_target.zig:63-72
        if (iter % 4 == 0) {
            const sz: usize = switch (iter % 16) {
                0 => 64,
                4 => 256,
                8 => 1024,
                else => 8192, // > sampling interval, always recorded
            };
            const p = std.c.malloc(sz);
            if (p) |ptr| std.c.free(ptr);
        }
```

`switch` here *returns* the size assigned to `const sz`; every arm is an expression. `else =>` is mandatory when the arms don't cover every possible value — an **exhaustive switch**, and a missing case is a *compile error*, not a silent fall-through. The last two lines show **optionals**: `std.c.malloc` returns `?*anyopaque` (a pointer that *might* be null), and `if (p) |ptr|` is the safe unwrap — the body runs *only* if `p` is non-null, binding the unwrapped pointer to `ptr`. No null-pointer dereference is possible here, because the type system forced you to handle the null case. Optionals are Chapter 9's main Zig lesson, [The shape of sismo](09-the-shape-of-sismo.md).

Finally, the payoff — `main` spawns the three workers, waits, and joins them:

```zig
// src/sample_target.zig:116-126
    var stop = std.atomic.Value(bool).init(false);
    const t_busy = try std.Thread.spawn(.{}, busyWorker, .{&stop});
    const t_sleepy = try std.Thread.spawn(.{}, sleepyWorker, .{&stop});
    const t_sdk = try std.Thread.spawn(.{}, sdkWorker, .{&stop});

    sleepUs(@as(u64, duration_ms) * 1000);

    stop.store(true, .monotonic);
    t_busy.join();
    t_sleepy.join();
    t_sdk.join();
```

`std.Thread.spawn(.{}, busyWorker, .{&stop})` launches `busyWorker` on a new OS thread, handing it the argument tuple `.{&stop}` — a pointer to the shared stop flag. The `.{}` is an **anonymous struct literal**; the first one is empty spawn options, the second is the function's arguments. `try` in front means "if this returns an error, propagate it up and out of `main`" — Zig's errors are *values*, checked by the compiler, with no exceptions and no hidden control flow (Chapter 9 again). After the timed sleep, `stop.store(true, .monotonic)` flips the flag; each worker's `while (!stop.load(...))` sees it and returns; `.join()` waits for each thread to finish. This **spawn / shared-atomic-flag / join** shape is exactly the pattern sismo's BPF ring-buffer worker uses in Chapter 11 — `sample-target` is the toy version of the real concurrency you'll dissect there.

> sismo targets **Zig 0.16** (`build.zig.zon` pins `minimum_zig_version = "0.16.0"`), which uses newer standard-library idioms than most tutorials online — `main` takes a `std.process.Init`, containers are *unmanaged* (you pass the allocator on every call). Don't pattern-match this code against a pre-0.13 tutorial; it'll mislead you. The 0.16 differences get flagged as they bite, and collected in the appendix [Zig from zero](A-zig-from-zero.md).

That CLI you'll be driving is dispatched in nine lines — `sismo record`, `prepare`, `snapshot`, `datasource` — by matching the first argument against string literals (`src/sismo.zig:65-96`), which is the next chapter's-worth of orientation we'll defer to Chapter 9.

---

## 1.6 What you now know

- A **profiler** answers "where did the time go," attributed to code. **Profiling** is the discipline of producing that answer cheaply enough to trust.
- **Instrumentation** measures every event exactly, but its overhead is proportional to event frequency, so it taxes hot paths hardest, suffers the **observer effect**, and can't see inlined or library code. Right for coarse events; wrong for "where do the cycles go."
- **Sampling** freezes the program at a fixed rate and records the **instruction pointer** and **call stack**. Its overhead is set by the sample rate — a dial you control — not by the program. **Statistical profiling** infers time from the *density* of those random snapshots.
- The error of a sampled estimate shrinks like **1/√N**: rare functions are noisy (you don't care), hot functions are pinned down (you do). The **99-Hz idiom** offsets the rate from round numbers to avoid **lock-step** bias.
- **On-CPU profiling** (sampling) sees running code; **off-CPU profiling** (scheduler tracing) sees *waiting*. **Wall-clock time** counts every elapsed second including sleep; **CPU time** counts only cycles actually executed. Knowing which clock you read tells you which tool to reach for.
- sismo is this book's worked example; **`sample-target`** is its legible-by-eye guinea pig, with one on-CPU thread, one off-CPU thread, and one SDK thread. You've now read real Zig — builtins, optionals, exhaustive switch, fixed-width and wrapping integers, `try`, and the spawn/atomic-flag/join concurrency shape.

The whole edifice rests on one unexamined assumption: that *something can interrupt the program a hundred times a second, photograph the instruction pointer, and hand control back — for almost nothing*. What hardware makes that interrupt cheap, and how does the CPU count events at all? That's the machine's own fitness tracker, the **PMU**.

[« Introduction](README.md)  ·  [Chapter 2 — The machine's fitness tracker: the PMU »](02-the-pmu.md)
