# Chapter 11 — The Linux CPU profiler II: the Zig loader

*Prerequisite: [Chapter 10 — The Linux CPU profiler I: the BPF programs](10-bpf-programs.md). Chapter 10 wrote the kernel half: two BPF programs, seven maps, a ring buffer full of `sismo_sample_rec`s waiting to be drained. This chapter is the userspace half that brings them to life — the Zig code that picks the counters, opens them, attaches the programs, runs the ring on a worker thread, interns each callstack, and emits a Perfetto `PerfSample`. This is where the BPF abstractions from Chapter 5 become a running process, and where Zig stops being gentle: threads, FFI, atomics, and the full cast zoo all land in one file.*

All citations are against `src/linux_bpf_capture.zig` in the sismo fork unless noted; the quoted symbol is the anchor if a line number has drifted.

---

## 11.1 The shape of the problem

A BPF object file on disk does nothing. Something in userspace has to load it into the kernel, wire its maps to real file descriptors, attach its programs to real events, and then sit in a loop pulling records out of the ring buffer. That something is the **loader** — `linux_bpf_capture.zig` — and its public surface is exactly two functions plus a struct:

```zig
// src/linux_bpf_capture.zig:435
pub fn init(
    gpa: std.mem.Allocator,
    target_pid: u32,
    focus: ?focus_presets.FocusPreset,
    density: ?f64,
) !*Capture {
```

`init` does everything — opens, loads, attaches, spawns the worker — and returns a heap-allocated `*Capture`. `shutdown` (`:601`) reverses it and returns a `Stats`. Between those two calls the worker thread runs autonomously, draining the ring and emitting samples; the main recorder thread is off blocking on a self-pipe waiting for the workload to exit (Chapter 9). That division — *one thread owns the ring, the rest of the program never touches it* — is the governing rule of this file, and we will earn it in §11.7.

The four parameters tell the whole story of what a CPU profile *is* on Linux. `gpa` is the allocator (Zig has no global `malloc`; Chapter 9, §9.4). `target_pid` is the workload to profile. `focus` is `null` for the ordinary "survey" recording or a preset like `.cache` for a precise event-timebase trace (Chapter 4). `density` scales the focus sample rate. Note the two `?` — both `focus` and `density` are **optionals**, Zig's null-safe "maybe a value" type; `null` means "use the default." We will read every one of these off real code.

Here is the file's job as a pipeline, end to end:

```
                          ┌──────────────────────────────────────────────┐
   selectCounters         │  Capture.init  (main thread, once)           │
   (CPUID → pmu_events) ──▶│  1. pick candidate PMU counters             │
                          │  2. bpf_object__open_mem + __load            │
   sched.bpf.o (@embed) ──▶│  3. open counter group → counters_pe map    │
                          │  4. attach on_sched_switch                   │
   resolveSampler ───────▶│  5. open per-CPU sampler → attach on_tick    │
   (survey vs focus)      │  6. ring_buffer__new(events_fd, onEvent)     │
                          │  7. std.Thread.spawn(workerEntry)  ──────┐   │
                          └──────────────────────────────────────────┼───┘
                                                                     ▼
   ring buffer ──▶ onEvent ──▶ handle ──▶ emitSample ──▶ internCallstack
   (kernel)        (callconv.c)  (worker thread)         ──▶ sismo_ds_emit ──▶ Perfetto
```

The rest of the chapter walks this diagram left to right.

---

## 11.2 Selecting counters: CPUID, not constants

The obvious question: which hardware counters does sismo read? You might expect a hardcoded list — `cpu-cycles`, `instructions`, `cache-misses`. That works, but it throws away the one thing modern Intel chips do well: a precise Top-Down breakdown (Chapter 2) needs the *exact* raw event encodings for *this* CPU model, and those differ per microarchitecture. Hardcoding them means a Top-Down on Skylake that is silently wrong on Alder Lake.

So sismo resolves counters at runtime. `selectCounters` is the fork in the road:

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

On x86-64 it tries `countersFromTable`, which reads the host's CPUID, looks the model up in the generated `gen/pmu_events.zig` table (built from Intel's perfmon database; ARCHITECTURE-MAP §2), and emits the raw event configs for *that* model. If the model isn't in the table — or we're on aarch64 — it falls back to `COUNTERS`, a comptime-known generic set (`:65`). That fallback is itself selected at compile time by `switch (builtin.cpu.arch)`: `builtin.cpu.arch` is a **comptime** value, known to the compiler, so the aarch64 arm and the x86 arm of the switch never both exist in the binary — the unused one compiles away entirely (Chapter 13 makes this the spine of portability).

The `if (countersFromTable(buf)) |list|` form is an **optional unwrap**: `countersFromTable` returns `?[]const Counter`, and the `|list|` capture binds and runs only when the result is non-null. Read it as "if this returned a list, use it." This is the safe counterpart to `.?`, which *asserts* non-null and panics if wrong.

The result is a slice of `Counter`, a small struct that says what to open and how to group it:

```zig
// src/linux_bpf_capture.zig:64
const Counter = struct { group: u8, src: Src, name: []const u8 };
```

`group` decides multiplexing (group 0 is the Top-Down L1 set, co-scheduled so its ratios are exact within the group; group 1 the cache/branch vitals). `name` is the *stable* string the trace carries, so the UI's counter catalog is keyed on a name, not a raw config. And `src` is a **tagged union** — our first one this chapter:

```zig
// src/linux_bpf_capture.zig:49
const Src = union(enum) {
    hw: linux.PERF.COUNT.HW,
    raw: u32,
};
```

A `Src` is *either* a generic perf `HARDWARE` event (like `CPU_CYCLES`) *or* a raw PMU config code, never both. The `union(enum)` form attaches a hidden tag so the type knows which variant it holds; you read it back with an exhaustive `switch` that the compiler forces you to cover (we see that in `openCounter`, §11.4). A missing case is a compile error — a feature, not a nuisance: add a third `Src` variant and every switch over it stops compiling until you handle it.

---

## 11.3 Loading the object: from embedded bytes to a live program

The naïve design loads the BPF object from a file at runtime — open `sched.bpf.o`, read it, hand it to libbpf. That works until you ship: now your binary needs a sibling `.o` next to it, and a profiler is supposed to be *one* binary. sismo's answer is to bake the object into the executable:

```zig
// src/linux_bpf_capture.zig:297
const bpf_obj_bytes = @embedFile("sched.bpf.o");
```

`@embedFile` reads the file *at compile time* and yields a `[]const u8` baked into the binary. The name `"sched.bpf.o"` resolves through `addAnonymousImport("sched.bpf.o", ...)` in `build.zig:299`, which points it at the clang-compiled output of `sched.bpf.c` (Chapter 16 walks the build graph that produces it). At runtime, `bpf_obj_bytes` is just an array of bytes already in memory.

Loading is two libbpf calls, both via `@cImport`. The loader pulls libbpf's headers and sismo's wire-format header straight into Zig:

```zig
// src/linux_bpf_capture.zig:27
const c = @cImport({
    @cInclude("bpf/libbpf.h");
    @cInclude("bpf/bpf.h");
    @cInclude("src/c/sismo_bpf/sismo_bpf.h");
});
```

`@cImport` parses those C headers and exposes every function, struct, and `#define` under the namespace `c`. C structs arrive as `c.struct_bpf_object`; the `SISMO_MAX_COUNTERS` macro from `sismo_bpf.h` becomes the comptime constant `c.SISMO_MAX_COUNTERS`. No bindgen step, no hand-written declarations — the header *is* the binding. Now the load:

```zig
// src/linux_bpf_capture.zig:501
const obj = c.bpf_object__open_mem(bpf_obj_bytes.ptr, bpf_obj_bytes.len, null) orelse
    return error.BpfOpen;
errdefer c.bpf_object__close(obj);
if (c.bpf_object__load(obj) != 0) return error.BpfLoad;
self.obj = obj;
```

`bpf_object__open_mem` parses the ELF in memory; `bpf_object__load` is where the **verifier** (Chapter 5) runs, the relocations resolve, and the JIT fires. If either fails, `init` returns a typed error — `error.BpfOpen` or `error.BpfLoad` — which the caller in `cmd_record.zig:1409` logs and degrades from. The `orelse return error.BpfOpen` converts libbpf's "null on failure" convention into Zig's error system in one operator: if `open_mem` returns null, propagate the error; otherwise bind `obj`.

The line that does the quiet, load-bearing work is `errdefer c.bpf_object__close(obj)`. An **errdefer** runs its cleanup *only* if the enclosing function returns an error after this point — so if `bpf_object__load` fails two lines later, the freshly-opened object is closed on the way out, and `init` leaks nothing. `init` is a chain of these: `errdefer gpa.destroy(self)` at the top (`:442`), `errdefer self.acc.deinit()` after the hashmap, `errdefer c.ring_buffer__free(self.rb)` after the ring. Each acquires a resource and registers its undo, so any failure unwinds exactly the resources acquired so far, in reverse. (The gotcha, which bites in `cmd_record.zig`: `errdefer` fires on the error path of `!T`, but *not* when an optional returns `null` — a `?T` that ends up null was not an error.)

Once loaded, the maps are just file descriptors looked up by name:

```zig
// src/linux_bpf_capture.zig:507
const counters_fd = c.bpf_map__fd(c.bpf_object__find_map_by_name(obj, "counters_pe") orelse return error.NoMap);
```

These four fds — `counters_pe`, `cfg`, `events` — are the only handles the loader needs into the kernel's view of the program. Everything else is built on them.

---

## 11.4 Opening the counter group

Recall from Chapter 10 that `on_sched_switch` reads the PMU by indexing the `counters_pe` map at `slot*MAX_CPUS + cpu`. The map is a `PERF_EVENT_ARRAY` — it holds perf-event fds, not values — and it starts empty. The loader's job is to open one real perf event per (counter, CPU) and *park its fd in the right slot* so the BPF program can read it.

The single open is `openCounter`, and it's where the `Src` union pays off:

```zig
// src/linux_bpf_capture.zig:1107
fn openCounter(cpu: u32, src: Src, group_fd: i32) ?i32 {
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
    const rc = linux.perf_event_open(&attr, -1, @intCast(cpu), group_fd, 0);
    const s: isize = @bitCast(rc);
    return if (s < 0) null else @intCast(s);
}
```

This is `perf_event_open` (Chapter 3) in counting mode — no sample period, just a free-running counter. The `switch (src)` is exhaustive: `.hw => |h|` captures the `HARDWARE` enum and turns it into a config with `@intFromEnum`; `.raw => |r|` captures the raw `u32` directly. The pid argument is `-1` and the cpu is real, which means *count on this CPU regardless of which thread runs* — system-wide per-CPU scope, the right choice for a profiler that credits whatever thread the scheduler put there.

The last three lines are a tour of Zig's casts, and each is doing something different:

- `@bitCast(rc)` reinterprets the raw `usize` return as a signed `isize` *without changing bits* — same width, new interpretation, so a kernel-returned `-EACCES` reads as a negative number.
- `@intCast(cpu)` narrows a `u32` to whatever `perf_event_open` wants, and *panics in safe builds if the value won't fit* — a deliberate trip-wire, not silent truncation.
- The `if (s < 0) null` makes `openCounter` return `?i32`: null on failure, the fd otherwise.

That `?i32` return is doing feature detection. A PMU has a fixed number of counters; if a follower won't co-schedule, its `perf_event_open` fails, `openCounter` returns null, and the caller simply skips it. The caller is a double loop over CPUs and counters:

```zig
// src/linux_bpf_capture.zig:530
const fd = openCounter(cpu, ctr.src, group_leader) orelse continue;
if (group_leader == -1) group_leader = fd;
try self.perf_fds.append(gpa, fd);
const fd_u: u32 = @intCast(fd);
var idx: u32 = @intCast(cslot * @as(usize, max_cpus) + cpu);
_ = c.bpf_map_update_elem(counters_fd, &idx, &fd_u, 0);
```

`orelse continue` is the whole policy: if the counter didn't open, move on. The fd that *did* open is remembered in `perf_fds` (so `shutdown` can close it), then written into `counters_pe` at the exact index `cslot * MAX_CPUS + cpu` the BPF side reads — the userspace and kernel halves agree on one arithmetic, computed in both languages. The first member of each group becomes `group_leader` (a `-1` fd starts a new group; a real fd joins it), so members of a group are co-scheduled by the kernel and read together. Distinct groups are time-multiplexed — which is exactly why `read_advance` in the BPF program scales by `enabled/running` (Chapter 10).

After the loops, the loader records which slots actually opened into `active_slots`, an ordered list where `active_slots[0]` is the timebase and the rest are followers (`:539`). Then it writes the target into `cfg` and attaches the first program:

```zig
// src/linux_bpf_capture.zig:546
var zero: u32 = 0;
_ = c.bpf_map_update_elem(cfg_fd, &zero, &target_pid, 0);
try self.attach("on_sched_switch");
```

`attach` is a four-line helper: find the program by name, `bpf_program__attach` it (libbpf reads the `SEC()` annotation and picks the right attach mechanism for a `tp_btf` program), and remember the returned link so `shutdown` can destroy it (`:595`).

---

## 11.5 Resolving the sampler: survey versus focus

The counter group counts, but nothing *fires* yet. A profiler needs an overflow source — an event that interrupts periodically so `on_tick` can grab a stack. The obvious question: what does sismo overflow on? The answer is the most consequential design choice in the file, and it depends entirely on `focus`.

`resolveSampler` returns a `SamplerCfg` describing what to sample on:

```zig
// src/linux_bpf_capture.zig:1162
fn resolveSampler(focus: ?focus_presets.FocusPreset, density: ?f64) ?SamplerCfg {
    const cycles_config = @intFromEnum(linux.PERF.COUNT.HW.CPU_CYCLES);
    const p = focus orelse return .{
        .typ = .HARDWARE,
        .config = cycles_config,
        .period = 1_000_003,
        .precise_ip = 0,
    };
```

`focus orelse return ...` is the heart of it. **orelse** here means: if `focus` is null (a survey), *return early* with the survey leader — generic `cpu-cycles`, period `1_000_003`, no PEBS. That period is **derived, not decreed**: it's the nearest prime to one million, and the prime matters because a round period like `1_000_000` would alias against any workload that does work on a million-cycle cadence, systematically over- or under-sampling the same code. A prime period guarantees the sample phase drifts across the workload's phase, so every region gets its statistical due (Chapter 1). `precise_ip = 0` means "arbitrary skid" — the survey accepts skid because it samples on cycles, which is everywhere, and the TMA/IPC denominators only need the *cycle* to be counted, not the exact instruction (Chapter 4).

If `focus` is *not* null, control falls past the `orelse return` and resolves the preset's event instead:

```zig
// src/linux_bpf_capture.zig:1170
const s = focus_presets.spec(p);
const period = scalePeriod(s.period, density);
switch (s.leader) {
    .cycles => return .{ ... },
    .role => |role| {
        const cfg = configForRole(role) orelse return null;
        return .{
            .typ = .RAW,
            .config = cfg,
            .period = period,
            .precise_ip = s.precise_ip,
            .sample_data_addr = s.sample_data_addr,
        };
    },
}
```

`focus_presets.spec(p)` returns the preset's `FocusSpec` — for `.cache`, that's the `MEM_LOAD_RETIRED.L3_MISS` event, `precise_ip = 2` (request PEBS), period `2003` (another prime, far shorter because L3 misses are far rarer than cycles), and `sample_data_addr = true` (focus_presets.zig:69). The `switch (s.leader)` is again exhaustive over a tagged union: `.cycles` keeps the cycles leader, `.role => |role|` resolves a model-specific raw config from the PMU table.

The crucial line is `const cfg = configForRole(role) orelse return null`. If this host's CPU model isn't in the perfmon table, `configForRole` returns null, and `resolveSampler` returns null — *the whole sampler is unavailable*. That is deliberate. The comment is blunt about why:

> We must NOT silently fall back to cycles, since that would change *what is measured* (a cache focus that secretly sampled cycles would be a lie).

A profiler is a structured lie about where time went (Chapter 1); the one lie it must never tell is *what it measured*. Better to record zero samples and say so than to record a million samples of the wrong event. The caller honors this — a null `sampler_cfg` prints a clear "leader event unavailable" message and records no CPU samples (`:556`), rather than papering over it.

`scalePeriod` reads off the `density` knob: it divides the preset's tuned period by the density multiplier, floored at 1 because the kernel rejects a zero period (`:1144`). Density 8 means an eighth of the period, eight times the samples.

---

## 11.6 Opening the sampler and the PEBS fallback ladder

Asking for PEBS and *getting* it are different things. A KVM guest usually lacks PEBS entirely; some kernels refuse to attach a `bpf_get_stack` program to a precise event. So `openSampler` doesn't ask once — it asks for the best precision and walks down a ladder until something works, opening the event *and* attaching `on_tick` to it as one unit:

```zig
// src/linux_bpf_capture.zig:1202
fn openSampler(cpu: u32, cfg: SamplerCfg, tick_prog: *c.struct_bpf_program) ?SamplerHandle {
    var want: u2 = cfg.precise_ip;
    while (true) {
        var attr = std.mem.zeroes(linux.perf_event_attr);
        attr.type = cfg.typ;
        attr.size = @sizeOf(linux.perf_event_attr);
        attr.config = cfg.config;
        attr.sample_period_or_freq = cfg.period; // freq mode left off
        attr.flags.precise_ip = want;
        if (want > 0) attr.sample_type |= linux.PERF.SAMPLE.CALLCHAIN;
        if (cfg.sample_data_addr and want > 0) attr.sample_type |= linux.PERF.SAMPLE.ADDR;
        const rc = linux.perf_event_open(&attr, -1, @intCast(cpu), -1, 0);
        const s: isize = @bitCast(rc);
        if (s >= 0) {
            const fd: i32 = @intCast(s);
            if (c.bpf_program__attach_perf_event(tick_prog, fd)) |link| {
                return .{ .fd = fd, .link = link, .precise_ip = want };
            }
            _ = std.c.close(fd); // attach refused this event; retry lower
        }
        if (want == 0) return null;
        want -= 1;
    }
}
```

`want` is a `u2` — a two-bit integer, exactly enough for `precise_ip` levels 0–3 — and the `while (true)` loop tries the requested level, then 1, then 0, returning the moment *both* the open and the attach succeed. Two failure modes are handled distinctly: a failed `perf_event_open` (`s < 0`) falls straight through to the decrement; a *succeeded* open whose `bpf_program__attach_perf_event` is refused has its fd closed (`std.c.close(fd)`) before retrying lower, so a rejected precise event doesn't leak a descriptor on every step down the ladder.

Two `sample_type` flags are conditional on precision. `CALLCHAIN` is requested whenever `want > 0` because the kernel rejects attaching a `bpf_get_stack` program to a PEBS event unless the event carries a callchain — without it the attach fails with `-EPROTO`. `ADDR` is requested only when the focus wants the data address *and* the event is still precise, because the data linear address (Chapter 4) only resolves on a precise event; once the ladder drops to `precise_ip = 0` the kernel can't supply it, so sismo stops asking rather than recording a meaningless `ctx->addr`.

The returned `SamplerHandle` carries `precise_ip` — *what actually worked*, not what was asked. The caller takes the minimum across all CPUs (`:570`) and stashes it in `sampler_precise_ip`, which the UI later reads from a trace marker so it never over-claims precision: a focus trace is only honestly "PEBS-precise" when this reached 2 (`:417`). If it fell short, the recorder prints a "samples will skid" warning (`:578`) so the downgrade isn't silent. This is the honest-degradation principle of §11.5 again, now at the level of a single bit of metadata.

The open-and-attach loop runs once per CPU (`:566`), so every CPU gets its own overflow source feeding the one shared `on_tick` program.

---

## 11.7 The worker thread and the one rule

Now the ring buffer. The naïve design polls it from the main thread between other work. That breaks the moment the main thread blocks — and sismo's main thread spends the whole recording *blocked* on a self-pipe waiting for the workload to finish (Chapter 9). A ring that's only drained when the main thread is free would overflow and drop samples. So sismo gives the ring its own thread:

```zig
// src/linux_bpf_capture.zig:588
self.rb = c.ring_buffer__new(events_fd, onEvent, self, null) orelse return error.RingBuf;
errdefer c.ring_buffer__free(self.rb);
self.worker = try std.Thread.spawn(.{}, workerEntry, .{self});
```

`std.Thread.spawn(.{}, workerEntry, .{self})` is Zig's thread launch: an options struct, a function, and a tuple of arguments. The thread handle goes into `self.worker` so `shutdown` can `join` it. `ring_buffer__new` registers `onEvent` as the per-record callback and hands `self` through as the opaque context.

`onEvent` is a **C callback**, so it has to speak the C ABI:

```zig
// src/linux_bpf_capture.zig:1065
fn onEvent(ctx: ?*anyopaque, data: ?*anyopaque, size: usize) callconv(.c) c_int {
    _ = size;
    const self: *Capture = @ptrCast(@alignCast(ctx.?));
    self.handle(@ptrCast(@alignCast(data.?)));
    return 0;
}
```

`callconv(.c)` declares the C calling convention — without it, Zig is free to use its own, and libbpf would call garbage. `?*anyopaque` is Zig's `void*`: a maybe-null pointer to anything. The context comes back as that opaque pointer, and recovering the real type is the **cast zoo** in its canonical form: `@alignCast` re-asserts the pointer's alignment (an `anyopaque` pointer has thrown its alignment away), then `@ptrCast` reinterprets it as `*Capture`. They must come as a pair — `@ptrCast` alone won't fix alignment, and dereferencing an under-aligned pointer is undefined behavior. The `ctx.?` unwraps the optional, asserting libbpf gave us a non-null context (it did; we passed `self`).

The worker loop itself is small:

```zig
// src/linux_bpf_capture.zig:1072
fn workerEntry(self: *Capture) void {
    while (!self.exit_requested.load(.acquire)) {
        _ = c.ring_buffer__consume(self.rb);
        serviceAcks(self);
        const ts: std.c.timespec = .{ .sec = 0, .nsec = 20 * std.time.ns_per_ms };
        _ = std.c.nanosleep(&ts, null);
    }
    _ = c.ring_buffer__consume(self.rb);
    serviceAcks(self);
}
```

Consume the ring, service any pending acks, sleep 20 ms, repeat — until `exit_requested` flips. After the loop it consumes once more, so no record dies in the ring on the way out. `exit_requested` is a `std.atomic.Value(bool)`, read with `.load(.acquire)`; `shutdown` writes it with `.store(true, .release)` (`:602`). The acquire/release pair is the **memory ordering** contract: the release-store on the main thread *happens-before* the acquire-load on the worker, so when the worker sees `true`, it also sees every write the main thread made before requesting exit. A plain bool would be a data race; the atomic with these orderings is correct and lock-free.

> **The one rule of this file:** the ring buffer is touched on the worker thread, and *only* the worker thread. `ring_buffer__consume` is not reentrant or thread-safe across the same ring. Perfetto's flush and stop callbacks (`onFlush`, `onStop`, `:1059`) fire on the *service's* task-runner thread, not the worker — so they must never consume the ring themselves. Instead they hand a completion handle to the worker through an atomic and let the worker do the final drain. Break this rule and you get a heisenbug: a torn ring read under concurrent consume, surfacing as corrupt samples or a crash far from the cause.

That hand-off is `serviceAcks`, and it's the prettiest concurrency pattern in the codebase:

```zig
// src/linux_bpf_capture.zig:1087
fn serviceAcks(self: *Capture) void {
    const fh = self.flush_req.swap(0, .acq_rel);
    if (fh != 0) {
        _ = c.ring_buffer__consume(self.rb); // emit everything up to the flush
        perfetto.sismo_flush_done(@ptrFromInt(fh));
    }
    const sh = self.stop_req.swap(0, .acq_rel);
    if (sh != 0) {
        _ = c.ring_buffer__consume(self.rb); // final drain while still active
        self.active.store(false, .release); // now stop emitting
        perfetto.sismo_stop_done(@ptrFromInt(sh));
    }
}
```

`onStop` (running on the service thread) does just `self.stop_req.store(@intFromPtr(s), .release)` — it casts the C++ completion object to a `usize` with `@intFromPtr` and parks it (`:1053`). The worker picks it up with `.swap(0, .acq_rel)`, which atomically reads the handle *and* resets it to 0, so it's claimed exactly once. Only then does the worker drain the ring, flip `active` off, and call `sismo_stop_done` (turning the `usize` back into a pointer with `@ptrFromInt`). The payoff the comment names: without acking the stop promptly, the service waits out its full ~5-second stop-ack timeout on *every* recording. The order matters too — the worker drains *while still active*, so the tail of the trace is emitted, and only then stops emitting.

---

## 11.8 Interning the callstack

A record arrives at `handle` (`:632`). If it's a `SISMO_EVT_KSYM` it updates the kernel-symbol dictionary (Chapter 10's `%pB` interning); if it's a sample and the source is active, it lands in `emitSample`. The interesting work there is turning a list of raw program counters into a Perfetto callstack — and the engine is an **interner**.

The obvious encoding writes the full stack — every frame's address, mapping path, build-id — into every sample. With tens of thousands of samples sharing the same hot frames, that's enormous redundancy. Perfetto's answer (Chapter 12) is **interning**: write each distinct path, build-id, frame, and callstack *once*, assign it a small integer id (an **iid**), and have later samples reference the iid. The `Interner` struct holds one hashmap per table:

```zig
// src/linux_bpf_capture.zig:320
const Interner = struct {
    paths: std.StringHashMapUnmanaged(u64) = .empty,
    build_ids: std.StringHashMapUnmanaged(u64) = .empty,
    func_names: std.StringHashMapUnmanaged(u64) = .empty,
    mappings: std.AutoHashMapUnmanaged(u64, u64) = .empty,
    frames: std.AutoHashMapUnmanaged(FrameKey, u64) = .empty,
    callstacks: std.StringHashMapUnmanaged(u64) = .empty,
    next_path: u64 = 1,
    // ...
};
```

Two hashmap flavors, by key type. `StringHashMapUnmanaged` keys on `[]const u8` (a path, a build-id, a function name); `AutoHashMapUnmanaged` derives a hash automatically for any non-slice key (a mapping's start address, a `FrameKey` struct). Both are **unmanaged** — the Zig 0.16 idiom — which means the map stores no allocator inside it; you pass the allocator to *every* call that might allocate. That's why you'll see `getOrPut(self.gpa, key)` and `deinit(self.gpa)` everywhere: the allocator rides in per-call, not in the struct. The `= .empty` default initializes a map with no backing storage, allocating lazily on first insert. The `next_*` counters hand out fresh iids starting at 1 (0 is reserved for "absent").

The single intern operation is `getOrPut`, and `internString` shows the full pattern:

```zig
// src/linux_bpf_capture.zig:924
const gop = try map.getOrPut(self.gpa, bytes);
if (gop.found_existing) return gop.value_ptr.*;
gop.key_ptr.* = try self.gpa.dupe(u8, bytes);
const iid = next.*;
next.* += 1;
gop.value_ptr.* = iid;
```

`getOrPut` returns a "get-or-put" result with a `found_existing` flag and pointers to the key and value slots. If the key was already there, return its iid — done, no allocation, no emit. If it's new, the key is `dupe`d (the incoming `bytes` borrows from the BPF record, which is about to be overwritten — the interner must own a copy), a fresh iid is minted, and — below this snippet — an `InternedData` message is written into the per-packet `idw` buffer so the new entry rides along with this sample. *Emitted exactly once*, by construction.

The callstack assembly (`internCallstack`, `:843`) is where two subtle details live. First, ordering: trace_processor assigns frame depth taking the *last* frame as the leaf, but BPF hands each stack section leaf-first, so each section is flipped with `std.mem.reverse` before appending (`:876`). Second, the join: kernel frames are called *from* the user frames across a syscall boundary, so they come *after* the user frames, making the kernel leaf the innermost frame — which is exactly how you want to read a flamegraph that bottoms out in the kernel (Chapter 8). User frames resolve to `(mapping, rel_pc)` via `linux_proc_maps` (Chapter 7); kernel frames carry their name inline from the `%pB` dictionary. The whole combined list of frame iids is interned one final time into a callstack iid, and `emitSample` writes the `PerfSample` referencing it (Chapter 12 takes the bytes from here).

---

## 11.9 What you now know

- The Linux CPU loader, `linux_bpf_capture.zig`, is one `init`/`shutdown` pair around a `Capture` struct; `init` opens, loads, attaches, and spawns; `shutdown` joins and reverses, returning **Stats**.
- **selectCounters** resolves PMU counters at runtime from CPUID and the generated **pmu_events** table, falling back to a comptime-known generic set — so a Top-Down breakdown is correct for *this* CPU, not a hardcoded guess.
- The BPF object is baked in with **@embedFile** and loaded with `bpf_object__open_mem` + `bpf_object__load` (where the verifier runs); maps become file descriptors; **errdefer** unwinds every partially-acquired resource.
- The counter group is opened with `perf_event_open` in counting mode and parked in `counters_pe` at the same `slot*MAX_CPUS+cpu` index the BPF program reads; a follower that won't co-schedule fails to open and is skipped (feature detection via `orelse continue`).
- **resolveSampler** is the survey-versus-focus fork: survey samples cycles at the prime period `1_000_003`; a focus samples its preset's precise event — and returns **null rather than silently sampling cycles**, because changing *what is measured* would be a lie.
- **openSampler** walks a **PEBS fallback ladder** (`precise_ip` down through 0), opening and attaching as one unit, and reports the precision that actually worked so the UI never over-claims.
- The **worker thread** owns the ring buffer alone — the one rule — draining it in a loop gated by an **atomic** `exit_requested` with acquire/release ordering; Perfetto's stop/flush callbacks fire on another thread and hand completion handles to the worker through atomics (`serviceAcks`), so the ring is never touched concurrently.
- Callstacks are **interned**: one hashmap per table (`StringHashMapUnmanaged` / `AutoHashMapUnmanaged`, the unmanaged 0.16 idiom), `getOrPut` mints each **iid** once, kernel frames sit innermost above the user frames, and sections are reversed so trace_processor reads depth correctly.
- And the Zig: **tagged unions** (`Src`, `Leader`) with exhaustive switches, **optionals** and `orelse`/`.?`, **comptime** arch dispatch, `@cImport` FFI and `callconv(.c)` callbacks, `?*anyopaque` user-data, the `@ptrCast`/`@alignCast`/`@intCast`/`@bitCast`/`@intFromPtr`/`@ptrFromInt` cast zoo, and `std.Thread.spawn` + `std.atomic.Value` orderings.

The worker has interned a callstack and called `sismo_ds_emit` with a `PerfSample`. But what are those bytes, exactly, and how do they become a packet in the `.pftrace`? The next chapter follows one sample from Zig struct to protobuf wire to Perfetto service buffer.

[« Chapter 10 — The Linux CPU profiler I: the BPF programs](10-bpf-programs.md)  ·  [Chapter 12 — From sample to Perfetto packet »](12-proto-encoding.md)
