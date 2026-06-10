# Chapter 6 — ftrace and the scheduler timeline

*Prerequisite: [Chapter 5 — eBPF from zero](05-ebpf-from-zero.md). You can now load a program into the kernel and aggregate inside it. This chapter steps back to the kernel's *other* tracer — **ftrace** — and the one tracepoint that lets you reconstruct, nanosecond by nanosecond, which thread ran on which CPU and which threads were merely waiting. That is the off-CPU half of the story sampling can't tell you, and it's the half sismo gets almost for free by embedding a piece of Perfetto.*

All file citations are against the sismo tree at `/home/zim/dev/sismo-test/sismo`; paths are quoted as `src/path:NN`.

---

## 6.1 The question sampling can't answer

Recall the split from [Chapter 1 — What a profiler is](01-what-a-profiler-is.md): **on-CPU** time is what a thread is *running*; **off-CPU** time is everything else — blocked on a lock, waiting for disk, parked because nothing woke it up. A timer- or PMU-driven sampler (Chapters 3-5) only fires *while a thread is on a CPU*. By construction it is blind to off-CPU time. A thread that spends 900 ms of a second asleep waiting on a mutex contributes zero samples for those 900 ms; the flame graph shows it as idle, which is technically true and completely useless when the bug *is* the wait.

So the obvious question: how do you measure time a thread spends *not running*? You can't sample it — there's nothing to interrupt. The trick is to stop watching threads and start watching the **scheduler**. Every time the kernel takes one thread off a CPU and puts another on, it knows exactly who left, who arrived, and why the one who left stopped (was it preempted, or did it block?). If you record every one of those transitions, you can reconstruct each thread's complete timeline after the fact: running here, runnable-but-waiting there, blocked on I/O over there — without ever sampling.

The naïve design is to poll `/proc/<pid>/stat` in a loop and watch the `state` field flip between `R` and `S`. Three things break:

1. **Resolution.** `/proc` reflects state *now*; a thread can run, block, wake, and block again several times between two polls. You see aggregates, not transitions.
2. **No "why" and no "where".** `/proc` won't tell you which CPU, or whether a switch was a voluntary block versus an involuntary preemption — exactly the distinction that separates "my code is slow" from "the scheduler is starving me."
3. **Cost.** Polling tightly enough to catch sub-millisecond switches means burning a core to parse text, perturbing the very thing you're measuring.

The kernel already knows every transition the instant it happens. The mechanism that lets you listen is ftrace.

---

## 6.2 ftrace: the kernel's built-in inspection ports

**ftrace** is the Linux kernel's own tracer — older than eBPF, compiled into essentially every distro kernel, and driven entirely through a virtual filesystem at `/sys/kernel/tracing`. Think of it as factory-installed inspection ports: you don't load anything, you don't need a compiler on the target, you flip a switch in a sysfs file and the kernel starts streaming records into a ring buffer that userspace drains. It grew from a function tracer into a general framework, but the part that matters here is its support for **tracepoints**.

A **tracepoint** is a statically-defined, stable instrumentation hook the kernel developers placed at semantically meaningful points and committed to keeping stable across versions. Each one has a name (`sched/sched_switch`, `power/cpu_frequency`) and a fixed set of fields. When tracing is enabled for a tracepoint, every time execution reaches that point the kernel writes a timestamped record — the field values — into the ftrace ring buffer. Unlike a kprobe (Chapter 5), a tracepoint is part of the kernel's published interface: its fields don't shift when an internal function is refactored.

The tracepoint that earns its keep for scheduling is **`sched_switch`**. It fires on *every context switch* and carries, at minimum, the outgoing thread's pid and priority, the incoming thread's pid and priority, and the outgoing thread's state (running/preempted vs. blocked). Two companions complete the picture: **`sched_waking`** and **`sched_wakeup`**, which fire when a sleeping thread is made runnable again (one at the moment another thread decides to wake it, one when it's actually placed on a run-queue). With `sched_switch` you know when a thread *stopped* running; with the wakeup pair you know when it became *eligible* to run again. The gap between "made runnable" and "next put on a CPU" is **scheduler latency** — time the thread was ready but the CPU was busy.

### Reconstructing a thread's timeline

Here is the reconstruction, mechanically, from nothing but `sched_switch` + the wakeup pair. Walk the stream of records in timestamp order, keeping a small state per thread:

```
        sched_switch              sched_waking         sched_switch
        (prev=T, next=U)          (T made runnable)    (prev=V, next=T)
            │                          │                    │
   T:  ─────┤ RUNNING on cpu0          │                    │
            │                          ▼                    ▼
            └──────────  SLEEPING ─────┬──── RUNNABLE ──────┤ RUNNING on cpu0 ───
                                       │     (ready, but    │
                          off-CPU: blocked     waiting)     │
                          └──────── thread_state ───────────┘
```

- A `sched_switch` with `prev=T` and a *blocked* prev-state ends T's running slice and starts an off-CPU **sleeping** interval.
- A `sched_waking`/`sched_wakeup` for T flips that interval to **runnable** — T is ready but no CPU has picked it up yet.
- The next `sched_switch` with `next=T` ends the wait and starts a new running slice, tagged with the CPU it landed on.

Do this for every thread and you have, per thread, a complete alternation of running and not-running intervals — and for each not-running interval, *why*. That reconstructed object is what Perfetto calls **thread_state**, and the running intervals specifically become **sched_slice** (Chapter 8). No sampling, no statistics, no √N error bar — these are exact records of real transitions.

> Note: `sched_switch` fires on *every* context switch on *every* CPU, system-wide. On a busy machine that is a firehose — hundreds of thousands of records per second. Perfetto mitigates this with a compact encoding (§6.4); it's also why this data source can't be cheaply pid-filtered in the kernel (§6.5).

---

## 6.3 ftrace versus eBPF — and why sismo uses both

You just spent Chapter 5 learning that eBPF can attach a *program* to `sched_switch` and aggregate in-kernel. So why would sismo reach for ftrace at all? The honest answer is that they are different tools for different jobs, and sismo uses each where it wins.

| | **ftrace** | **eBPF** |
|---|---|---|
| What it does at the hook | Emits a **raw record** into a ring buffer | Runs an **arbitrary program** |
| In-kernel compute | None — userspace does all analysis | Full aggregation, filtering, maps |
| Setup | Write sysfs files; no loader, no verifier | Compile → verify → JIT → attach |
| Ubiquity | On essentially every kernel | Needs a recent kernel + BTF for CO-RE |
| sismo's use | **Scheduling timeline** (this chapter) | **CPU sampling** + per-thread counters (Ch. 10-11) |

The decisive trade is *where the work happens*. ftrace dumps raw events and lets userspace — here, Perfetto's `trace_processor` — do the reconstruction in §6.2 after the fact. eBPF lets you do that reconstruction *in the kernel*, which is the right call when you need to aggregate at firehose rates or sample stacks on a PMU overflow.

Sismo's own BPF program, in fact, *also* hooks `sched_switch` — but for a completely different reason. It isn't building a timeline; it's reading per-thread hardware counters at each switch so it can credit cycle deltas to the outgoing thread:

```c
// src/c/sismo_bpf/sched.bpf.c:234
SEC("tp_btf/sched_switch")
int BPF_PROG(on_sched_switch, bool preempt, struct task_struct *prev,
             struct task_struct *next) {
```

That is the same tracepoint, attached as a `tp_btf` BPF program (Chapter 5's typed raw-tracepoint flavor), doing in-kernel work — reading PMU counters and updating per-thread storage (Chapter 10). The *scheduling timeline* — the running/runnable/sleeping intervals you read in the Perfetto UI — comes from the **ftrace** path instead. Two consumers of one tracepoint, each playing to its strength: BPF for low-latency per-thread counter math, ftrace for the bulk event stream that becomes the timeline.

So rather than reinvent the timeline reconstruction in BPF, sismo borrows the most battle-tested ftrace consumer in existence.

---

## 6.4 Sismo doesn't drive ftrace — it embeds traced_probes

Here is the move that defines this chapter. Perfetto already ships a production-grade ftrace consumer: a daemon called **`traced_probes`** whose entire job is to configure ftrace, drain its ring buffers, parse the raw records, and re-emit them as Perfetto protobuf packets that `trace_processor` knows how to turn into `sched_slice` and `thread_state` tables. Writing all of that from scratch — the sysfs choreography, the per-format binary parsing, the compact scheduling codec — would be a project unto itself, and a strictly worse one.

So sismo doesn't reimplement it. It *links* `traced_probes` straight into its own binary and runs it on a worker thread. The C++ glue is a thin skeleton that constructs Perfetto's `ProbesProducer` and connects it to sismo's in-process tracing service:

```cpp
// src/c/sismo_traced_probes.cc:35
void RunWorker(State* s) {
  s->task_runner =
      std::make_unique<perfetto::base::MaybeLockFreeTaskRunner>();
  s->producer = std::make_unique<perfetto::ProbesProducer>();
  s->producer->ConnectWithRetries(s->producer_socket.c_str(),
                                  s->task_runner.get());
  s->ready.store(true, std::memory_order_release);
  s->task_runner->Run();  // blocks until Quit()
```

`ProbesProducer` is Perfetto's own object — the heart of the real `traced_probes` daemon. Sismo isn't wrapping it from the outside; it *is* `traced_probes`, hosted inside the sismo process. The pattern mirrors how sismo hosts the tracing service itself (the comment at `sismo_traced_probes.cc:6` calls out that it copies `sismo_traced.cc`'s worker-thread skeleton): build the task runner and the producer *on the worker thread*, signal `ready`, then block in `Run()` until someone calls `Quit()`. The `std::memory_order_release` store on `ready` paired with the acquire-load in the `create` entry point (`sismo_traced_probes.cc:68`) is the handshake that lets the spawning thread know the producer has issued its connect before returning.

The Zig side is a four-function wrapper, and its most interesting line is a compile-time guard:

```zig
// src/sismo_traced_probes.zig:13
comptime {
    if (builtin.os.tag != .linux) {
        @compileError("sismo_traced_probes is Linux-only; traced_probes' " ++
            "ftrace + procfs producer doesn't exist on macOS or Windows");
    }
}
```

`@compileError` inside a `comptime` block is Zig's way of refusing to even build nonsense. ftrace is a Linux kernel facility; there is no macOS `traced_probes`. Rather than ship a stub that fails at runtime, sismo makes the impossibility a *compile* error on the wrong platform — and the caller in `cmd_record.zig:79` selects this import only on Linux, swapping in an empty `struct {}` everywhere else:

```zig
// src/cmd_record.zig:79
const linux_traced_probes = switch (builtin.os.tag) {
    .linux => @import("sismo_traced_probes.zig"),
    else => struct {},
};
```

This `comptime` os-switch idiom is the spine of sismo's portability and gets its own treatment in [Chapter 13 — Scheduling and the cross-platform mirror](13-cross-platform.md). For now the point is narrow: on Linux, sismo's scheduling timeline is *upstream Perfetto code*, embedded, not rebuilt.

### Wiring it into the record path

`runRecordLinux` constructs the embedded producer right after the tracing service, on its own worker thread, unless `--no-sched` was passed:

```zig
// src/cmd_record.zig:1379
const probes = if (no_sched)
    null
else
    linux_traced_probes.create(prod_sock) catch |err| blk: {
        std.debug.print(
            "sismo record: traced_probes attach failed: {s} — sched events disabled\n",
            .{@errorName(err)},
        );
        break :blk null;
    };
defer if (probes) |p| linux_traced_probes.destroy(p);
```

Note the shape: `create` returns an error union, and on failure sismo *degrades* — it prints a warning and continues with `probes = null`, sched events simply disabled, rather than aborting the whole capture. A profiler that can't attach the scheduler timeline should still give you CPU samples. The `defer` tears the producer down LIFO, before the service it connected to.

---

## 6.5 The config: which tracepoints, and why those

A `ProbesProducer` sitting on the socket does nothing until the consumer's **TraceConfig** asks it to. The producer advertises a data source named `linux.ftrace`; the config names that data source and hands it an **`FtraceConfig`** submessage listing exactly which tracepoints to enable. Sismo builds that config in Zig, by hand, as protobuf bytes (the encoder is the subject of [Chapter 12 — From sample to Perfetto packet](12-proto-encoding.md)). The whole thing is small enough to read in one go:

```zig
// src/perfetto_proto.zig:135
fn encodeFtraceConfig(gpa: std.mem.Allocator, _: LinuxFtraceEntry) ![]u8 {
    var w = ProtoWriter.init(gpa);
    errdefer w.deinit();
    const events = [_][]const u8{
        "sched/sched_switch",
        "sched/sched_waking",
        "sched/sched_wakeup",
        "sched/sched_process_exit",
        "power/cpu_frequency",
        "power/cpu_idle",
    };
    for (events) |e| try w.writeString(1, e);

    var compact = ProtoWriter.init(gpa);
    defer compact.deinit();
    try compact.writeBool(1, true); // CompactSchedConfig.enabled
    try w.writeMessage(12, compact.bytes());
    return w.buf.toOwnedSlice(gpa);
}
```

Read it field by field. Each string is written as `ftrace_events (field 1) = "<group>/<event>"`, the repeated field that tells `traced_probes` which sysfs tracepoints to switch on. The first four are the scheduling set from §6.2:

- **`sched/sched_switch`** — every context switch; the spine of the timeline.
- **`sched/sched_waking`** and **`sched/sched_wakeup`** — the wakeup pair that turns a blocked interval into a runnable (latency-bearing) one.
- **`sched/sched_process_exit`** — so a thread that dies mid-trace has its final slice closed cleanly rather than dangling.

The last two are not scheduling at all — they're power:

- **`power/cpu_frequency`** and **`power/cpu_idle`** drive `trace_processor`'s `cpufreq` and `cpuidle` counter tracks. As the comment at `perfetto_proto.zig:129` explains, those feed the `linux.cpu.utilization.*` standard-library views that compute megacycle and frequency figures. There's an honest caveat baked into the code comment: DVFS tracepoints only fire on a *transition*, so a core pinned at one frequency for the whole trace emits nothing and those derived views silently degrade to runtime-only. The events are cheap to ask for and free when nothing changes; sismo asks.

### compact_sched: surviving the firehose

The last two lines are the most important for keeping the trace from drowning. `sched_switch` on a busy box is a torrent, and the naïve encoding — a full protobuf message per switch, with field tags and a fresh interned comm string each time — is enormously wasteful when the same handful of fields repeat hundreds of thousands of times. Perfetto's answer is **`compact_sched`**: a columnar encoding that packs switch/waking events into parallel arrays of deltas with a per-bundle comm-string table, instead of one fat message each.

```zig
    try compact.writeBool(1, true); // CompactSchedConfig.enabled
    try w.writeMessage(12, compact.bytes());
```

This is `CompactSchedConfig.enabled (field 1) = true`, nested as `FtraceConfig.compact_sched (field 12)`. The field numbers come straight from `protos/perfetto/config/ftrace/ftrace_config.proto`, cited in the doc comment at `perfetto_proto.zig:125`. Turning it on is the difference between a scheduling trace that fits in a ring buffer and one that overflows it on a multi-core machine in seconds.

### One deliberate non-feature: no pid filter

Look back at the `LinuxFtraceEntry` type sismo passes in. It's empty:

```zig
// src/perfetto_proto.zig:76
pub const LinuxFtraceEntry = struct {
    // Today: hardcoded sched events. Future: configurable.
};
```

There is no field to scope ftrace to the workload's pid — because ftrace's scheduling tracepoints are inherently **system-wide**. `sched_switch` fires for *every* thread on *every* CPU; you cannot tell the kernel "only switches involving pid 4217." The comment in the record path is blunt about it:

```zig
// src/cmd_record.zig:1437
// ftrace stays system-wide because traced_probes can't filter
// by pid. trace_processor handles separating the workload's
// events out post-hoc.
entries_buf[n_entries] = .{ .linux_ftrace = .{} };
```

So sismo records the *whole machine's* scheduling and lets `trace_processor` slice out the workload's threads later with SQL — `utid` joins against the workload's `upid` (Chapter 8). This is the exact opposite of the CPU sampler, whose BPF program *does* filter to the target's process subtree in-kernel (`sched.bpf.c:266`, the `task_in_target_tree` walk that is one of the fixes documented in [Chapter 18 — The Linux fix](18-the-linux-fix.md)). Two data sources, two scoping models: in-kernel subtree filtering for sampling, system-wide capture plus post-hoc SQL for scheduling. The asymmetry is forced by the tools — and worth holding onto, because it explains why a sismo trace's `sched_slice` table contains threads you never asked about while its `perf_sample` table is tightly scoped.

---

## 6.6 What lands in the trace

After `traced_probes` drains ftrace, parses the raw records, and re-emits them, `trace_processor` ingests the result into two tables that are the materialized form of the §6.2 reconstruction:

- **`sched_slice`** — one row per interval a thread was *running*: `ts`, `dur`, `cpu`, `utid`, `end_state` (why it stopped), `priority`. This is the on-CPU timeline.
- **`thread_state`** — one row per interval in *any* state, including off-CPU: `Running`, `Runnable`, `Sleeping`, `Uninterruptible Sleep`, and the rest. This is where off-CPU time finally becomes visible and queryable.

These are the same tables a recording from the real, standalone `traced_probes` would produce — because it *is* the real `traced_probes` (`ARCHITECTURE-MAP §5`). Sismo inherits Perfetto's schema, its SQL engine, and its UI tracks for free, which is the whole reason it emits Perfetto at all (Chapter 8). On macOS there is no ftrace; the analogue is the **kdebug** facility, which sismo drives through `macos_sched_capture.zig` to populate equivalent kernel-state tables — the cross-platform mirror of this chapter, taken up in [Chapter 13 — Scheduling and the cross-platform mirror](13-cross-platform.md).

---

## 6.7 What you now know

- **Sampling is blind to off-CPU time** — a parked thread can't be interrupted — so measuring *why a thread isn't running* means watching the **scheduler**, not the thread.
- **ftrace** is the kernel's built-in, always-present tracer, driven through `/sys/kernel/tracing`, and **tracepoints** are its stable, statically-defined hooks.
- **`sched_switch`** plus the **`sched_waking`**/**`sched_wakeup`** pair are enough to reconstruct each thread's full alternation of **running**, **runnable**, and **sleeping** intervals — Perfetto's **sched_slice** and **thread_state**.
- **ftrace versus eBPF** is raw-records-out versus program-in-kernel; sismo uses ftrace for the scheduling timeline and eBPF for CPU sampling, and both happen to hook `sched_switch` for different jobs.
- Sismo **embeds Perfetto's `traced_probes`** (`ProbesProducer`) on a worker thread rather than reimplementing the ftrace consumer — guarded to Linux with a `comptime @compileError`, degrading gracefully if attach fails.
- The **`FtraceConfig`** sismo encodes by hand asks for the four scheduling tracepoints plus two power tracepoints, and enables **`compact_sched`** to survive the context-switch firehose.
- ftrace scheduling is inherently **system-wide** — no in-kernel pid filter — so the workload's threads are separated out later with SQL, the mirror image of the BPF sampler's in-kernel subtree filter.

You now have raw addresses arriving from both the sampler (Chapter 5) and the scheduler timeline (this chapter) — but an address like `0xffffffff8129a4b0` is not a name. The next chapter is how a number becomes `mem_cgroup_commit_charge`: unwinding the stack, and turning each frame's address into a symbol.

[« Chapter 5 — eBPF from zero](05-ebpf-from-zero.md)  ·  [Chapter 7 — Stacks and symbols »](07-stacks-and-symbols.md)
