# Chapter 13 — Scheduling and the cross-platform mirror

*Prerequisite: [Chapter 6 — ftrace and the scheduler timeline](06-ftrace-and-scheduling.md) and [Chapter 9 — The shape of sismo](09-the-shape-of-sismo.md). You've seen how Linux reconstructs an on/off-CPU timeline from `sched_switch`, and you've seen sismo's one-binary shape. This chapter delivers the third thing a profiler must do — record the scheduler — and uses it to teach the spine of sismo's portability: how **comptime** lets one data flow have two operating-system backends, with the wrong one compiled out of existence rather than guarded at runtime.*

All citations are against the sismo tree at `/home/zim/dev/sismo-test/sismo`; paths like `src/cmd_record.zig:62`. The quoted symbol is the reliable anchor — search if a line number has drifted.

---

## 13.1 Why scheduling is a separate data source at all

You have CPU samples (Chapters 10–12): every millisecond or so, *who is on this core, and what's its stack?* That tells you where CPU time goes. It does **not** tell you when a thread was *off* the CPU and why — blocked on I/O, waiting on a lock, preempted by something hungrier. A flamegraph built from on-CPU samples is silent about all the time your thread spent doing nothing, which is frequently where the latency actually lives.

The obvious question: couldn't the CPU sampler just notice the gaps? It can't. A periodic sampler only fires *while a thread runs*; a thread that's asleep for 200 ms generates zero samples and leaves no trace of having existed. To see off-CPU time you need a different signal entirely — an event the kernel emits *at the moment of every context switch*, naming the thread going off-CPU and the thread coming on. That is the **scheduler trace**, and it is a fundamentally different data source from CPU sampling: event-driven, not periodic; sourced from the scheduler, not a PMU counter overflow.

sismo records it as exactly that — its own Perfetto data source, landing in its own tables (`sched_slice`, `thread_state`), merged onto the same timeline as the samples. The interesting part is that the *signal* is the same idea on every OS — "tell me about every context switch" — but the *machinery* that produces it is completely different on Linux versus macOS. This is the cross-platform mirror: one data-flow shape, two implementations, and a compile-time switch choosing which one exists in your binary.

---

## 13.2 One data flow, two backends

Recall the end-to-end picture from Chapter 9: a producer fills a buffer with `TracePacket`s, the in-process Perfetto service collects them, and a `.pftrace` falls out the bottom. Everything downstream of "emit a `TracePacket`" is OS-independent — the proto encoders (Chapter 12), the service, `trace_processor`, the UI. So portability lives entirely *upstream* of the packet: each OS needs its own way to **produce** scheduling packets, and from there the pipeline is shared.

Here is the mirror for the scheduler data source:

```
                        ┌─────────────────────────────────────────┐
   Linux                │              shared, OS-agnostic         │
   ┌──────────────┐     │                                          │
   │ traced_probes│     │   ┌──────────┐   ┌─────────────┐         │
   │ (ftrace +    │────▶│   │ Perfetto │   │trace_       │   .pftrace
   │  procfs)     │  TP │   │ service  │──▶│ processor   │──▶ sched_slice
   └──────────────┘     │   │(in-proc) │   │  (SQL)      │     thread_state
   sched_switch/waking  │   └──────────┘   └─────────────┘         │
                        │        ▲                                 │
   macOS                │        │ TP                              │
   ┌──────────────┐     │        │                                 │
   │ kdebug reader│─────┼────────┘                                 │
   │ (KERN_KDEBUG │  TP │                                          │
   │  DBG_MACH_   │     └─────────────────────────────────────────┘
   │  SCHED)      │       TP = TracePacket (Zig-encoded bytes)
   └──────────────┘
   sismo.macos_sched
```

On Linux, sismo does *not* parse `sched_switch` itself. It embeds upstream Perfetto's **`traced_probes`** producer — the same code path Chapter 6 described — as an in-process worker thread, and lets it do the ftrace reading. On macOS there is no ftrace; the analogous kernel firehose is **kdebug**, read through the `KERN_KDEBUG` sysctl, the same channel Apple's `trace(1)` and Instruments use (`src/macos/kdebug.zig:6`). Two readers, two kernel APIs, two source files — feeding one downstream.

> Note: "two backends" is not "two code paths in one function with an `if`." It's two *modules*, only one of which is even compiled for a given target. The next sections show how Zig arranges that — and why doing it at compile time, not runtime, is the whole point.

---

## 13.3 The `struct {}` stub: importing a module that can't exist

Here's the design tension. `cmd_record.zig` is the one recorder for every OS. It must *name* `macos_sched_capture` to use it on macOS — but `macos_sched_capture.zig` opens with a hard guard that the file refuses to compile off macOS:

```zig
// src/macos_sched_capture.zig:78
comptime {
    if (builtin.os.tag != .macos) @compileError("macos_sched_capture is macOS-only");
}
```

That `@compileError` is deliberate — the module pulls in Mach and kdebug headers that don't exist on Linux, so compiling it there is meaningless. But a naïve `const macos_sched_capture = @import("macos_sched_capture.zig");` at the top of the shared recorder would drag that `@compileError` into *every* build. How do you import a module on the platform that has it, and import *nothing* on the platform that doesn't, from a single line of source?

The answer is to make the import itself a **comptime** choice, resolving to an empty struct as the fallback:

```zig
// src/cmd_record.zig:62
const macos_sched_capture = switch (builtin.os.tag) {
    .macos => @import("macos_sched_capture.zig"),
    else => struct {},
};
```

`builtin.os.tag` is a **comptime-known** value — the compiler knows the target OS before it emits a single instruction. So this `switch` is evaluated at compile time: on macOS, `macos_sched_capture` *is* the real module; on Linux, it is `struct {}`, an empty namespace with no fields, no functions, nothing to analyze. The `@compileError` inside the real module is never reached because the real module is never imported. This is the **`struct {}` stub idiom**, and it repeats for every OS-specific capture the recorder names:

```zig
// src/cmd_record.zig:79
const linux_traced_probes = switch (builtin.os.tag) {
    .linux => @import("sismo_traced_probes.zig"),
    else => struct {},
};

const linux_bpf_capture = switch (builtin.os.tag) {
    .linux => @import("linux_bpf_capture.zig"),
    else => struct {},
};
```

Symmetric: on Linux these two are the real BPF and traced_probes modules; on macOS they're empty structs, and the macOS captures are real instead. The shared recorder holds references to *all four* by name, and exactly the two relevant to the target survive compilation. The unused stubs cost nothing — an empty struct generates no code.

### Why a stub and not an `#ifdef`

A C programmer's instinct is `#ifdef __APPLE__` around the include. Zig's stub idiom does the same job but keeps the *name* live in all builds: `cmd_record.zig` can write `macos_sched_capture.Capture` in a branch, and on Linux that branch is comptime-dead (it lives behind a `builtin.os.tag == .macos` test) so the reference to a field of `struct {}` is never analyzed. You get the textual uniformity of "the name always exists" with the compile-out behavior of `#ifdef` — without a preprocessor, and with the full type checker still watching the live branch.

---

## 13.4 The dispatcher modules: one name, the OS picks the body

The stub idiom solves "name an OS-specific module from shared code." A related problem: some modules are *genuinely portable in interface* but need an OS-specific *body*. The heap control channel (Chapter 14) is the same idea everywhere — a socket that passes a file descriptor — but the POSIX and Windows mechanics differ. Rather than make every caller branch, sismo uses a **dispatcher module**: a thin file that re-exports whichever implementation matches the target.

```zig
// src/heap_protocol.zig:16
const impl = if (builtin.os.tag == .windows)
    @import("heap_protocol_windows.zig")
else
    @import("heap_protocol_posix.zig");

pub const Listener = impl.Listener;
pub const listenForAttach = impl.listenForAttach;
pub const acceptAndReceive = impl.acceptAndReceive;
pub const connectAndAttach = impl.connectAndAttach;
```

Every consumer says `@import("heap_protocol.zig")` and gets the right backend transparently (`src/heap_protocol.zig:4`). `heap_ring.zig` does the identical trick for the shared-memory ring — POSIX `shm_open` versus a Windows file mapping (`src/heap_ring.zig:16`). The difference from §13.3's stubs: a dispatcher *always* resolves to a real implementation (there's a body for every OS, or a TODO that's still a real file), whereas a stub resolves to *nothing* on platforms that lack the feature. Stubs are for "this capability doesn't exist here"; dispatchers are for "this capability exists everywhere but is built differently."

The payoff is that the rest of the codebase is OS-blind. `cmd_record.zig`, `heap_capture.zig`, and the preload client all speak to `heap_protocol`/`heap_ring` as if there were one implementation — because, from where they sit, there is.

---

## 13.5 The runtime half: capabilities, gated by comptime

The compile-time switch decides *what exists*. A second, parallel structure decides *what the user is allowed to ask for* — and it, too, is computed from the target rather than hardcoded per platform. sismo packs the per-OS feature matrix into a namespace of comptime booleans:

```zig
// src/cmd_record.zig:525
const PlatformCaps = struct {
    const supports_pid_attach = builtin.os.tag == .macos;
    const supports_sched = builtin.os.tag == .macos or builtin.os.tag == .linux;
    const supports_cpu = builtin.os.tag == .macos or builtin.os.tag == .linux;
    const supports_heap = builtin.os.tag == .macos;
};
```

Read it off rather than memorize it: scheduling and CPU sampling exist on **both** macOS and Linux (the mirror this chapter is about); heap profiling and `--pid` attach are macOS-only *today* (Linux `LD_PRELOAD` and pidfd-based exit watching are planned, `src/cmd_record.zig:520`). These constants then drive both the help text and the argument parser. The help printer emits a `--no-cpu` line only where CPU capture exists:

```zig
// src/cmd_record.zig:580
if (comptime PlatformCaps.supports_cpu) {
    std.debug.print("                    [--no-cpu | --external-cpu]\n", .{});
}
```

and the parser *rejects* a flag whose capability the running OS lacks:

```zig
// src/cmd_record.zig:714
if (comptime !PlatformCaps.supports_cpu) return rejectUnsupported("--no-cpu", "cpu");
```

Because `supports_cpu` is comptime-known, `rejectUnsupported` and the entire branch behind it vanish from the binary on a platform where the capability is present — there's no dead runtime check, and no way for a Linux build to even *contain* the macOS-only `--pid` handling. The capability matrix is **derived, not decreed**: one source of truth (`PlatformCaps`) shapes the synopsis, the help body, and the validation, so they can't drift apart.

> **The one rule of cross-platform sismo:** the target is known at compile time, so let `comptime` delete the other OS entirely. Never branch at runtime on something the compiler already knows — a stub, a dispatcher, or a `comptime` boolean turns "the wrong platform's code" into code that was never emitted, which is both faster and impossible to misconfigure.

The top-level dispatch is the same move at the largest scale — `runRecord` forwards to a whole per-OS function, and the unused one is dead:

```zig
// src/cmd_record.zig:842
if (comptime builtin.os.tag == .macos) return runRecordMacos(init, &args);
if (comptime builtin.os.tag == .linux) return runRecordLinux(init, &args);
```

---

## 13.6 The Linux backend: borrow traced_probes whole

On Linux, sismo's scheduler data source is *not sismo's code*. It is upstream Perfetto's `traced_probes`, the ftrace+procfs producer from Chapter 6, embedded as an in-process worker thread. The Zig side is a wrapper so thin it's almost just a name:

```zig
// src/sismo_traced_probes.zig:31
pub fn create(producer_socket: [:0]const u8) !*ProbesSvc {
    const ptr = c.sismo_traced_probes_create(producer_socket.ptr);
    if (ptr == null) return Error.StartFailed;
    return @ptrCast(ptr.?);
}
```

`runRecordLinux` spins it up alongside the BPF CPU collector and lets it self-register when the consumer's `TraceConfig` asks for ftrace:

```zig
// src/cmd_record.zig:1382
linux_traced_probes.create(prod_sock) catch |err| blk: {
    // ... degrade gracefully if the probes producer won't start
};
```

What ftrace events does the trace request? sismo encodes the `FtraceConfig` in Zig — the same hand-rolled proto encoding from Chapter 12 — naming exactly the scheduler tracepoints Chapter 6 introduced:

```zig
// src/perfetto_proto.zig:138
const events = [_][]const u8{
    "sched/sched_switch",
    "sched/sched_waking",
    "sched/sched_wakeup",
    "sched/sched_process_exit",
    "power/cpu_frequency",
    "power/cpu_idle",
};
```

`sched_switch` reconstructs the on/off-CPU timeline (`thread_state`); `sched_waking`/`sched_wakeup` attribute *who woke whom* (the wakeup chains a flamegraph can't show); `sched_process_exit` keeps the process tree honest; the two `power/` events feed the CPU-frequency tracks. The whole config is one `[_][]const u8` literal looped into the proto writer (`src/perfetto_proto.zig:146`) — and from there the data rides the shared pipeline straight into `sched_slice` and `thread_state`. sismo's contribution on Linux is *assembly*, not parsing: it owns the config and the service, and rents the firehose.

`sismo_traced_probes.zig` itself carries the same hard guard the macOS modules do, in the other direction:

```zig
// src/sismo_traced_probes.zig:14
comptime {
    if (builtin.os.tag != .linux) {
        @compileError("sismo_traced_probes is Linux-only; traced_probes' " ++
            "ftrace + procfs producer doesn't exist on macOS or Windows");
    }
}
```

— which is exactly why §13.3's stub must wrap it: name it from shared code, but only ever import it where it can compile.

---

## 13.7 The macOS backend: kdebug, and a CPU sampler built from scratch

macOS has no ftrace and no perf_event_open. The scheduler firehose is **kdebug** — the kernel's tracepoint stream — read through `KERN_KDEBUG` sysctls (`src/macos/kdebug.zig:4`). Each event is a fixed 64-byte record:

```zig
// src/macos/kdebug.zig:36
pub const KdBuf = extern struct {
    timestamp: u64,
    arg1: u64,
    arg2: u64,
    arg3: u64,
    arg4: u64,
    arg5: u64, // thread ID
    debugid: u32,
    cpuid: u32,
    unused: u64,
};
```

That `extern struct` (Chapter 14 covers the keyword in depth) guarantees the C layout the kernel writes, and a `comptime` assert nails the size so a header change can't silently corrupt the parse (`src/macos/kdebug.zig:48`). `macos_sched_capture.zig` reads the `DBG_MACH_SCHED` subset of these, maintains a process/thread cache so each process is emitted once (`src/macos_sched_capture.zig:60`), and publishes the `sismo.macos_sched` data source (`src/macos_sched_capture.zig:30`).

There is a subtlety the Linux side doesn't have. Perfetto's schema knows `sched_slice` and `thread_state` natively for *Linux* ftrace data. macOS sched lands in the generic-kernel tables (`GenericKernelTaskState`, `GenericKernelProcessTree`) instead, and the process tree there is *incremental* — the service merges successive patches rather than re-reading a full snapshot. sismo expresses that merge as a tiny **ProtoVM** program (a Perfetto bytecode that says "for each process in this patch, find-or-create the matching process in the maintained tree and merge"), hand-encoded in Zig:

```zig
// src/perfetto_proto.zig:793
pub fn macosSchedVmProgram(gpa: std.mem.Allocator) ![]u8 {
```

The detail to carry forward isn't the bytecode; it's the shape. Linux gets to *reuse* Perfetto's native ftrace schema; macOS has to *describe* its tree-merge to the service. Same downstream tables-and-UI goal, more work on the macOS producer to get there — the mirror is symmetric in intent, asymmetric in effort.

### macOS CPU sampling: the analogue of Chapters 10–11

Scheduling isn't the only thing macOS must build by hand. The Linux CPU profiler was two chapters of BPF and a Zig loader (Chapters 10–11); macOS has no BPF, so its CPU sampler is a **Mach** sampler — a worker thread that periodically suspends each thread, reads its registers, and walks the frame-pointer chain via framehop (`src/macos_cpu_samples_capture.zig:14`). The lifecycle mirrors Chapter 11's worker pattern exactly: one thread owns all state, does the heavy setup (`task_for_pid`, image enumeration, framehop registration) on its own stack, then loops.

The clever bit is borrowed from samply: don't unwind a thread that hasn't run. Each thread's accumulated CPU time is a cheap read that needs no suspend (`src/macos/mach_sampler.zig:191`), so the sampler checks the delta first and only suspends + unwinds threads that actually burned CPU since last time:

```zig
// src/macos_cpu_samples_capture.zig:361
const cpu_now = sampler.threadCpuTimeUs(state.thread) catch return;
const delta = cpu_now -% state.last_cpu_us;
state.last_cpu_us = cpu_now;
```

`-%` is Zig's wrapping subtraction — a deliberate choice for a monotonic counter delta where you want modular arithmetic, not an overflow panic. When `delta` is zero the thread idled and the unwind is skipped; otherwise the sampler suspends the thread, snapshots its registers, walks via `unwinder.walkSnapshot` (`src/unwinder.zig:141`), resumes, and emits a `PerfSample` (`src/macos_cpu_samples_capture.zig:384`) — the *same* `PerfSample` proto the BPF path emits (Chapter 12). Two utterly different sampling mechanisms — kernel BPF on a PMU overflow versus userspace Mach thread-suspend on a timer — converging on one packet type, hence one `perf_sample` table, one flamegraph.

---

## 13.8 Why `check.zig` exists: forcing the analyzer to look

There's a trap hiding in everything above. The `@compileError` guards (§13.3, §13.6) only fire *if the compiler analyzes the block they're in*. And the stub idiom is specifically designed so the wrong-OS module is *never* imported — so its guard never fires, which is correct. But it means the portable modules are only ever compiled for the *current* host. Edit `heap_wire.zig` on a Linux box and you could break the Windows layout without any local build ever noticing, because nothing on Linux imports the Windows path.

The naïve fix is "cross-compile the whole binary for every OS in CI" — slow, and it needs Perfetto and the Rust bridge present for every target. sismo's answer is a dedicated compile sentinel, `check.zig`, that imports the OS-portable modules and *calls* their public functions so the semantic analyzer is forced to visit every body — without linking or running anything:

```zig
// src/check.zig:45
pub export fn sismo_check_dispatchers() void {
    var path_buf: [128]u8 = undefined;
    _ = heap_protocol.socketPath(1, &path_buf) catch {};
    var listener = heap_protocol.listenForAttach(1) catch return;
    defer listener.close();
    _ = heap_protocol.acceptAndReceive(&listener) catch {};

    _ = heap_ring.RingBuffer.create(4096) catch {};
    _ = heap_ring.RingBuffer.attach(0, 4096) catch {};
}
```

The file is *never executed* — the calls are wrapped in `catch {}` and may run with garbage arguments; correctness isn't the point, *analysis* is (`src/check.zig:9`). `zig build check -Dtarget=x86_64-windows` compiles this one file as an object for Windows, dragging the Windows dispatchers through the type checker and tripping any `@compileError` or `comptime` size assert that a real Windows build would. It's how a Linux developer catches a cross-platform regression in a portable file without a Windows machine, Perfetto, or the Rust libs. The `comptime` deletion that makes sismo's portability cheap is the same property that makes it *invisible* on the wrong host — and `check.zig` is the sentinel that makes it visible again on demand.

---

## 13.9 What you now know

- **Scheduling** is a distinct data source from CPU sampling — event-driven at every **context switch**, not periodic — and it's the only way to see *off-CPU* time, which the on-CPU flamegraph is structurally blind to.
- sismo records it through a **cross-platform mirror**: one OS-agnostic data flow (producer → in-process Perfetto service → `trace_processor` → `.pftrace`), two producer backends — Linux's embedded **`traced_probes`** ftrace reader and macOS's **kdebug** reader (`sismo.macos_sched`).
- The **`struct {}` stub idiom** (`cmd_record.zig:62`) lets shared code name an OS-specific module that resolves to an empty namespace off-platform, so a module's `@compileError` guard never fires where it can't compile.
- A **dispatcher module** (`heap_protocol.zig`, `heap_ring.zig`) re-exports the matching backend so callers stay OS-blind — stubs are for "doesn't exist here," dispatchers for "built differently here."
- **`PlatformCaps`** is a namespace of **comptime** booleans, **derived not decreed**: it drives help text, the synopsis, and argument rejection from one source of truth, with the wrong platform's branches deleted by the compiler.
- Linux *rents* the firehose (traced_probes + Perfetto's native `sched_slice`/`thread_state`); macOS *builds* it (kdebug + a **ProtoVM** tree-merge, plus a from-scratch Mach CPU sampler that mirrors the BPF path's `PerfSample` output).
- **`check.zig`** exists because comptime deletion hides the other OS's code from the local build; it force-analyzes the portable modules for any target so cross-platform regressions surface without cross-compiling the world.

The scheduler and CPU sources are now accounted for on both platforms. The third in-process producer — heap — has its own machinery: a dormant preload client, a lock-free shared-memory ring, and the memory orderings that keep them in sync. That's next.

[« Chapter 12 — From sample to Perfetto packet](12-proto-encoding.md)  ·  [Chapter 14 — Heap profiling »](14-heap-profiling.md)
