# Glossary

Every bolded term in the book, one place. Chapter references point to where the term is taught in depth — if a term appears mid-chapter without a definition next to it, it is almost certainly here. Symbols and lowercase identifiers (Zig builtins, function names, field names) are alphabetized by their first letter, ignoring leading `@`, `.`, `_`, and `--`.

> Citations in the chapters are against the sismo tree at time of writing; the quoted symbol or function name is the reliable anchor — search if a line number has drifted.

---

**`--pid`** — the command-line flag that attaches a profiler to an already-running process by id. The trip-up: on Linux sismo has *no* `--pid`. The kernel-side subtree filter follows `real_parent` from a launched root, so you `spawn` the target under sismo instead. `--pid` is a macOS-only path. (Ch. 19)

**`.acquire`** — a memory ordering on an atomic *load*. Everything the writer did *before* its matching `.release` store becomes visible to you after an `.acquire` load of the same location. The pairing is the point: an acquire-load alone guarantees nothing — it must be read against a release-store. (Ch. 14)

**`.monotonic`** — the weakest useful memory ordering: the operation is atomic (no torn read/write) but imposes *no* ordering on surrounding memory. Use it for a counter or flag whose value is all you care about; never use it to publish data another thread will read. (Ch. 11, 14)

**`.release`** — a memory ordering on an atomic *store*. Every write you did before it is guaranteed visible to any thread that later does an `.acquire` load of the same location. Pairs with `.acquire`; a release-store by itself orders nothing. (Ch. 14)

**8 KiB stack snapshot** — the fixed-size copy of a thread's user stack that the heap preload client grabs at allocation time, to be unwound *later* off the hot path. The trade: 8 KiB is enough for most stacks and cheap to memcpy; a deeper stack is silently truncated rather than slowing the allocator. (Ch. 14)

**99 Hz** — the sampling frequency sismo (and Brendan Gregg) prefer over a round 100 Hz. The reason is **lock-step aliasing**: a 100 Hz timer beats against periodic workloads (timers, frame loops) that also run at multiples of 100, so you keep sampling the same phase. 99 is co-prime with those rhythms, so samples land everywhere. (Ch. 1, 2)

**`?*anyopaque`** — Zig's optional pointer-to-anything, the type a C callback's user-data argument arrives as. You get it back as an untyped, maybe-null pointer and must `@ptrCast`/`@alignCast` it to your real type. The trip-up: the cast restores the type but not safety — you are asserting you know what it points to. (Ch. 11)

**`@alignCast`** — a Zig builtin that re-asserts a pointer's alignment, needed when a cast (often from `*anyopaque`) has lost the compiler's alignment knowledge. It is a *checked* assertion in safe builds: get it wrong and you trap, you don't silently corrupt. Distinct from `@ptrCast`, which changes the pointee type, not alignment. (Ch. 11)

**`@bitCast`** — reinterprets the *bits* of a value as another same-sized type, no conversion. Used to read a proto `sint`/`fixed` field's `i32` as a `u32` for the wire, or vice versa. Contrast `@intCast`, which range-checks and converts the *number*; `@bitCast` keeps the bit pattern and changes the meaning. (Ch. 11, 12)

**`@cImport`** — a Zig builtin that parses a C header at compile time and exposes its declarations as a Zig namespace. This is how sismo calls libbpf and perf without hand-written bindings. The trip-up: it imports C's *type* rules too, so you meet `?*anyopaque`, `callconv(.c)`, and the cast zoo at the boundary. (Ch. 1, 11)

**`@embedFile`** — a Zig builtin that reads a file at compile time and bakes its bytes into the binary as a `[]const u8`. sismo embeds the compiled BPF object this way, so the one binary carries its own kernel program. (Ch. 11, 16)

**`@intCast`** — converts an integer to a narrower or wider type with a *range check* in safe builds (it traps if the value doesn't fit). Contrast `@bitCast` (same bits, new type) and `@intFromPtr` (address to integer). (Ch. 11)

**`@intFromPtr`** — turns a pointer into the integer that is its address. Half of the pointer/integer round-trip; the other half is `@ptrFromInt`. Used when an address must travel through a field that is just a number (a wire format, a map key). (Ch. 11)

**`@ptrCast`** — reinterprets a pointer as pointing to a different type, changing the pointee type without touching the address or alignment. Almost always paired with `@alignCast`. The trip-up: it does not check the new type is correct — it's an assertion, not a conversion. (Ch. 11)

**`@ptrFromInt`** — turns an integer back into a pointer of a given type. The dangerous half of the round-trip with `@intFromPtr`: the compiler trusts that the integer is a valid address. (Ch. 11)

**ASLR (Address Space Layout Randomization)** — the kernel loads a program's libraries at a randomized base address each run, so a captured user instruction pointer means nothing without knowing that base. Symbolization subtracts the base (`base_avma`) to recover a stable, image-relative address. The kernel analogue is **KASLR**. (Ch. 7)

**`AutoHashMapUnmanaged`** — Zig's hash map whose hash/equality is derived automatically from the key type, in the "unmanaged" flavor (you pass the allocator to each method instead of storing it). sismo uses it to intern integer-keyed things; the string-keyed sibling is `StringHashMapUnmanaged`. (Ch. 11)

**BPF** — see **eBPF**. In this book "BPF" and "eBPF" are used interchangeably for the modern in-kernel virtual machine. (Ch. 5)

**BPF ring buffer** — a BPF map type (`RINGBUF`) that streams variable-length records from a kernel program to userspace with a single shared buffer and no per-record syscall. The trip-up: it is *not* the perf mmap ring buffer of Chapter 3 — it's a newer, BPF-specific channel that sismo's BPF programs write samples into. (Ch. 3, 5, 10)

**`BPF_CORE_READ`** — a libbpf macro that reads a field through a chain of kernel-struct pointers using **CO-RE** relocations, so the access survives kernel-version layout changes. The plain dereference would hardcode an offset; `BPF_CORE_READ` lets the loader patch it. (Ch. 10)

**`BPF_F_NO_PREALLOC`** — a map-creation flag telling the kernel *not* to preallocate all entries up front. sismo sets it on its task-storage map, where one entry per live task would otherwise be wasteful. The trip-up: no-prealloc trades memory for a small allocation cost on first touch. (Ch. 10)

**BTF (BPF Type Format)** — compact type-description metadata the kernel and libbpf use to know the layout of every struct at load time. It is what makes **CO-RE** and `tp_btf` tracepoints possible: the relocations are resolved against the running kernel's BTF. (Ch. 5)

**BTF-powered raw tracepoint** — see **`tp_btf` tracepoint**. (Ch. 5, 10)

**Brendan Gregg's 99-Hz idiom** — the convention of sampling at 99 Hz rather than 100 to dodge lock-step aliasing, named for the performance engineer who popularized it. See **99 Hz**, **lock-step**. (Ch. 1)

**C callback** — a function you hand to C (or libbpf) for it to call back later. In Zig it must be marked `callconv(.c)` and usually receives a `?*anyopaque` user-data pointer. The trip-up: the callback runs in C's world, so errors can't propagate as Zig error unions — you stash state through the user-data pointer. (Ch. 11)

**C++ calls into Zig, once per row** — the shape of one leg of sismo's symbolization bridge: the C++ trace-query shim invokes a Zig function one time per nameless frame row. Names the *direction and frequency*, which is what tells you where the cost and the lifetime boundaries are. (Ch. 15)

**CO-RE (Compile Once, Run Everywhere)** — the technique that lets a single compiled BPF object run on many kernel versions: field accesses are recorded as relocations against **BTF** and patched to the right offsets at load time. The trip-up: CO-RE fixes *struct layout* drift, not API drift — a removed field still fails. (Ch. 5, 10)

**CPU sample** — one record produced when a PMU counter overflows on-CPU: an instruction pointer plus a captured call stack, attributed to whatever thread was running. Contrast a **sched_slice**, which is an off-CPU timeline interval, not a point sample. (Ch. 17)

**CPU time** — time a thread spent actually executing on a CPU. Contrast **wall-clock time**, which also counts time the thread spent blocked. A program can have tiny CPU time and huge wall time (it was waiting). (Ch. 1)

**CPU-bound** — a workload whose progress is limited by computation, so it is almost always on-CPU and a CPU sampler sees it well. Contrast an I/O-bound workload, which spends its time off-CPU where sampling is blind. (Ch. 1)

**CPUID** — the x86 instruction that reports the processor's identity and features. sismo reads it to pick the right **`pmu_events`** table, so the counter encodings it programs match the actual silicon — *derived, not decreed*. (Ch. 2, 11)

**`Component`** — in `build.zig`, a struct grouping the pieces (sources, flags, dependencies) of one buildable unit, so the per-OS pipeline can assemble them by switching at comptime. (Ch. 16)

**Consumer** — the Perfetto role that reads finished trace data out of the service's buffers and writes the `.pftrace`. sismo hosts the consumer as a worker thread in its single process. Contrast **Producer** (writes data in) and **Service** (owns the buffers). (Ch. 8, 9)

**DWARF Call Frame Information** — debug tables (in `.eh_frame`/`.debug_frame`) that describe how to unwind a stack frame-by-frame without frame pointers, by encoding where the return address and saved registers live at each instruction. Heavier than frame-pointer unwinding but works on optimized code. The kernel's lighter analogue is **ORC**. (Ch. 7)

**`DYLD_INSERT_LIBRARIES`** — the macOS environment variable that preloads a dylib into a target process before its own code runs — how sismo injects its allocator-interposing heap client. The Linux analogue is `LD_PRELOAD`. (Ch. 14)

**EACCES** — the "permission denied" errno. The trip-up the book hammers: when BPF program *load* is blocked by kernel lockdown, you get `EACCES` that looks like a perf-permission problem but is really the verifier/lockdown path — a red herring chased and ruled out in the fix. (Ch. 18, 19)

**`FtraceConfig`** — the Perfetto config sub-message that says which ftrace tracepoints to enable and how to encode them. sismo hand-builds one with four scheduling and two power tracepoints and `compact_sched` on. Distinct from **`TraceConfig`**, the top-level config that contains it. (Ch. 6)

**Group 0 / Group 1** — sismo's two counter groups, each a leader plus followers opened together so the kernel schedules them as a unit and their ratios stay exact. The split exists because there are more events than physical counters; grouping bounds what multiplexes against what. (Ch. 2)

**IBS (Instruction-Based Sampling)** — AMD's precise-sampling hardware: it tags a real instruction and records its precise IP plus data address, fixing **skid**. The Intel counterpart is **PEBS**; Linux exposes both through the `precise_ip` knob. (Ch. 4)

**IPC (instructions per cycle)** — a derived metric: the **instructions** counter divided by the **cycles** counter. High IPC means the core retired a lot per cycle; low IPC signals stalls. The trip-up: IPC is only trustworthy when both counters ran for the same fraction of time (see **scaling**). (Ch. 2)

**`InternedData`** — the Perfetto `TracePacket` sub-message carrying the dictionary entries (an id-to-value mapping) that later packets reference by **iid**, so repeated strings and frames are sent once. (Ch. 12)

**KASLR (Kernel ASLR)** — randomization of the kernel's load address each boot, the kernel-space sibling of **ASLR**. It is why kernel symbolization must happen against `kallsyms` (or be interned in-kernel via `%pB`) rather than from a fixed address map. (Ch. 7, 10)

**KVM guest** — a virtual machine under the KVM hypervisor. The book's recurring caveat: KVM guests often expose *no* **PEBS**, so a `precise_ip` request degrades or `cycles:pp` fails — the honest reason a focus recording can come back skiddy. (Ch. 4)

**LEN** — protobuf wire type 2, "length-delimited": a varint byte-count followed by that many bytes. It carries strings, bytes, and nested messages. Contrast **VARINT** (wire type 0), which carries integers inline. (Ch. 8, 12)

**`LRU_HASH`** — a BPF hash map that evicts least-recently-used entries when full, so it can't grow without bound. sismo uses it where a fixed cap is fine and old entries are safe to drop. (Ch. 10)

**`LazyPath`** — a `build.zig` value standing for a path that won't exist until an earlier build step runs (e.g. the clang-compiled BPF object). It defers resolution until the dependency graph is walked. (Ch. 16)

**Leader** — see **leader**. (Ch. 2, 11)

**Mach** — the microkernel layer under macOS. sismo's macOS CPU sampler is built on Mach thread/task APIs (the from-scratch analogue of the Linux perf path), and the macOS scheduler reader on **kdebug**. (Ch. 13)

**ORC** — the Linux kernel's own unwinder format, a simpler and faster alternative to **DWARF** CFI used specifically to unwind *kernel* stacks. Same job (recover caller frames), lighter table. (Ch. 7)

**PEBS (Precise Event-Based Sampling)** — Intel's hardware that, on a counter overflow, records the *precise* instruction pointer (plus registers and a data linear address) rather than a skidded one. The AMD counterpart is **IBS**; both are reached via `precise_ip`. (Ch. 4)

**PEBS fallback ladder** — sismo's `openSampler` strategy of *asking high* (`precise_ip=2`) and stepping down honestly if the kernel/hardware can't deliver, rather than failing outright. The point: degrade to skiddy on a KVM guest instead of recording nothing. (Ch. 11)

**`PERCPU_ARRAY`** — a BPF array map with one independent copy per CPU, so concurrent BPF instances on different CPUs never contend. sismo uses it for scratch and per-CPU counter state. The trip-up: reading "the value" means summing across CPUs. (Ch. 5, 10)

**`PERF_EVENT_ARRAY`** — a BPF map that holds perf-event file descriptors keyed by CPU, the bridge a `perf_event` BPF program uses to read its own overflow counters via `bpf_perf_event_read_value`. (Ch. 10)

**`PERF_SAMPLE_ADDR`** — the perf sample-format bit that requests the **data linear address** be included in each sample. Paired with `precise_ip` and a memory event, it tells you *which address* a cache miss touched, not just where the code was. (Ch. 4, 10)

**PMC (Performance Monitoring Counter)** — one hardware register inside the **PMU** that counts occurrences of a chosen event. There are only a handful of programmable ones, which is the root cause of **counter multiplexing**. (Ch. 2)

**PMU (Performance Monitoring Unit)** — the on-chip block of counters that tally microarchitectural events (cycles, instructions, cache misses) essentially for free, making sampling cheap. The hardware Chapter 1's sampling rides on. (Ch. 2)

**PMU counters** — see **PMC**. The events sismo's BPF reads and diffs each context switch. (Ch. 2, 10)

**`PerfSample`** — the Perfetto `TracePacket` payload sismo emits for one CPU sample: a callstack iid, the timestamp, the cpu, and (for focus) a data address. Lands in the `perf_sample` SQL table. (Ch. 12, 17)

**Perfetto trace** — the output file (`.pftrace`): a stream of `TracePacket` protobufs that the Perfetto UI and `trace_processor` can read. sismo emits Perfetto so it inherits an existing UI, schema, and SQL engine rather than inventing them. (Ch. 8)

**PerfettoSQL** — the SQL dialect `trace_processor` exposes over a loaded trace, with built-in tables like `perf_sample` and `sched_slice`. How you query a sismo profile after recording. (Ch. 8)

**Performance Monitoring Counter** — see **PMC**. (Ch. 2)

**Performance Monitoring Unit** — see **PMU**. (Ch. 2)

**`PlatformCaps`** — a comptime struct of booleans declaring which data sources a target OS supports (CPU, sched, heap), so code can branch on capabilities at compile time and dead-strip the rest. (Ch. 13)

**Poisson sampling** — the heap profiler's statistical sampling: rather than recording every allocation, it records one whenever a randomly drawn byte threshold is crossed, so sampling probability is proportional to bytes allocated. The trip-up: each recorded sample stands for `sample_size` bytes and must be scaled up, not counted as one. (Ch. 14)

**Precise Event-Based Sampling** — see **PEBS**. (Ch. 4)

**Producer** — the Perfetto role that *generates* trace data and writes it into the service's buffers. sismo's data sources (CPU, sched, heap) are producers running as worker threads. Contrast **Consumer** and **Service**. (Ch. 8, 9)

**`ProfilePacket`** — the Perfetto packet type carrying heap-profile data (allocations, sample sizes, callstacks), emitted on flush by sismo's heap path. The heap analogue of `PerfSample` on the CPU path. (Ch. 14)

**`ProtoVM`** — sismo's macOS helper that merges process-tree snapshots and builds Perfetto protos for the kdebug scheduler reader. Named for assembling proto structures programmatically rather than streaming raw ftrace records. (Ch. 13)

**`RINGBUF`** — the BPF ring-buffer map type. See **BPF ring buffer**. (Ch. 5, 10)

**`SCM_RIGHTS`** — the Unix-socket control-message type that passes an open *file descriptor* from one process to another. sismo's heap client uses it to hand the shared-memory and control fds across the process boundary at attach. (Ch. 14)

**`SEQ_INCREMENTAL_STATE_CLEARED`** — a `TracePacket` sequence flag announcing "forget all interned ids before this packet; the dictionary restarts here." It bounds how far back a reader must remember interned data, and lets a trace be split safely. (Ch. 8, 12)

**`SEQ_NEEDS_INCREMENTAL_STATE`** — the sequence flag marking a packet that *references* earlier interned ids, so a reader knows it can't be understood standalone. Pairs with `SEQ_INCREMENTAL_STATE_CLEARED`. (Ch. 8, 12)

**`SISMO_EVT_KSYM`** — the wire-format record type sismo's BPF emits to ship an interned kernel symbol name (resolved in-kernel via `%pB`) to userspace, so kernel frames carry names despite KASLR. (Ch. 10)

**Service** — the Perfetto role that owns the trace buffers and arbitrates between producers and consumers. The classic Perfetto deployment runs it as a separate `traced` daemon; sismo hosts it *in-process* on a worker thread. (Ch. 8, 9)

**`Src`** — sismo's Zig `union(enum)` describing where a perf event comes from (e.g. a hardware event vs a raw config), which the loader switches on to fill the `perf_event_attr` `type`/`config`. A worked example of a tagged union. (Ch. 3, 11)

**`Stats`** — the loader's small struct of running counters (samples seen, dropped, etc.) for diagnostics on the ring-buffer worker thread. (Ch. 11)

**`StringHashMapUnmanaged`** — Zig's hash map keyed by string slices, "unmanaged" (allocator passed per call). sismo's string interner uses it with `getOrPut` to assign each unique string one iid. The integer-keyed sibling is `AutoHashMapUnmanaged`. (Ch. 11)

**`TASK_STORAGE`** — a BPF map type that attaches a value to each `task_struct`, indexed by the task itself rather than a hand-rolled pid key. sismo stores per-thread counter state here; combined with `BPF_F_NO_PREALLOC` it costs memory only for tasks it actually touches. (Ch. 5, 10)

**The one rule** — the book's per-chapter governing principle, stated as a single bold callout. Chapter 2's is "a counter is trustworthy exactly to the degree its `time_running` equals its `time_enabled`." Chapter 5's is **the one rule of writing BPF**. Chapter 11's is the worker-thread/atomic-handshake discipline. (Ch. 2, 5, 11)

**The one rule of this chapter** — see **The one rule**; the phrasing Chapter 16 uses for build-as-code: nothing runs until the dependency graph is walked. (Ch. 16)

**`TraceConfig`** — the top-level Perfetto config message describing a tracing session: buffers, duration, and which data sources to enable. It *contains* the per-source configs like `FtraceConfig`. (Ch. 6, 9)

**`TracePacket`** — the atomic unit of a Perfetto trace: one protobuf message in the stream, carrying a timestamp and exactly one payload (a sample, a sched event, interned data, …). A `.pftrace` is just a sequence of these. (Ch. 8, 9, 12)

**VARINT** — protobuf wire type 0: an integer encoded seven bits at a time, low byte first, high bit = "more bytes follow." Small numbers take one byte. Contrast **LEN** (wire type 2) for length-delimited data. (Ch. 12)

**Wall-clock time** — elapsed real time between two points, regardless of whether the thread was running or blocked. Contrast **CPU time** (only on-CPU execution). The gap between them is off-CPU time. (Ch. 1)

**Zig 0.16** — the Zig language version sismo targets. It matters because Zig pre-1.0 changes std-library and syntax between releases (unmanaged containers, I/O APIs), so code that compiles on 0.16 may not on a neighbor. (Ch. 1, 9)

**Zig calls into Rust, by name** — the shape of one leg of the symbolization bridge: Zig invokes a Rust FFI entry point referenced *by symbol name* across the static library. Names which side initiates and how the link is resolved. (Ch. 15)

**Zig hands Rust a Zig function that Rust calls during the call** — the third bridge shape: a `callconv(.c)` read-stack callback Zig passes *into* Rust, which Rust invokes synchronously while unwinding. The trip-up: the callback's lifetime is exactly the duration of the outer call — no storing it. (Ch. 15)

**`__interpose`** — the macOS mechanism (a special `__DATA,__interpose` section) that swaps one function for another at load time. sismo's heap client uses it to replace `malloc`/`free` with recording wrappers. The Linux analogue is plain symbol preloading. (Ch. 14)

**acquire-load** — an atomic load with `.acquire` ordering. See **`.acquire`**. (Ch. 14)

**anonymous (struct/union field)** — a struct or union member with no name, whose fields splice into the parent. Used in the heap wire format's `cmsghdr` handling. Distinct from an **anonymous struct literal**. (Ch. 14)

**anonymous struct literal** — Zig's `.{ ... }` value whose type is inferred from context, used to pass options bundles and build composite values inline. The trip-up: it has no name, so it only works where the target type is known. (Ch. 1)

**atomic memory ordering** — the rule attached to an atomic operation (`.monotonic`/`.acquire`/`.release`/…) that constrains how surrounding non-atomic memory may be reordered around it. The whole subject exists because compilers and CPUs reorder memory; orderings are how you forbid the reorderings that would break a handshake. (Ch. 11, 14)

**atomic operations with explicit memory orderings** — see **atomic memory ordering**; the phrasing for Zig's `@atomic*` builtins where you must name the ordering at every call. (Ch. 14)

**`base_avma`** — the actual virtual memory address a module was loaded at (its load bias). Subtracting it from a captured address yields an **image-relative address** that's the same across runs despite ASLR — the key to offline symbolization. (Ch. 7, 15)

**bitmask** — using `i & (N-1)` (with `N` a power of two) to keep an index inside `[0, N)`. In BPF it does double duty: it's both the wrap and the *proof to the verifier* that the index is in bounds. See **masking the index**. (Ch. 5, 10)

**`bpf_get_smp_processor_id`** — a BPF helper returning the current CPU number, used to index per-CPU maps from inside a program. (Ch. 5)

**`bpf_get_stack`** — the BPF helper that walks and copies the current call stack (kernel and/or user) into a buffer. sismo's `on_tick` uses it to capture the stack at a sample. The "unwind where the memory is" half of stacks-and-symbols. (Ch. 5, 7)

**`bpf_perf_event_read_value`** — the BPF helper that reads a perf counter's value *together with* its enabled/running times, so the program can apply multiplexing **scaling** correctly. Reading the raw count alone would lie when the counter time-shared. (Ch. 5)

**branch-misses** — a PMU event counting mispredicted branches. High counts point to unpredictable control flow stalling the pipeline. One of the survey events. (Ch. 2)

**build runner** — the Zig executable that *runs* `build.zig`: it builds the dependency graph the script describes, then walks only the requested parts. The mental shift: `build.zig` defines a graph; the build runner executes it. (Ch. 16)

**build-id** — a unique hash embedded in an ELF/Mach-O binary, used to match a runtime module to the exact on-disk file (and its symbols) during offline symbolization. The trip-up: matching by *path* is fragile (files move/rebuild); matching by build-id is exact. (Ch. 7)

**builtins** — Zig's `@`-prefixed compiler intrinsics (`@import`, `@embedFile`, `@ptrCast`, …). They are not functions in a library — they're language operations the compiler implements directly. (Ch. 1)

**cache-misses** — a PMU event counting memory accesses that missed a cache level. A survey event; the **focus** recording drills into a specific one (L3-miss loads) with PEBS to get the missing address. (Ch. 2)

**call stack** — the chain of return addresses describing who-called-whom at a moment in time. A sample's call stack is what lets a flame graph attribute time to a path, not just a single function. (Ch. 1, 7)

**`callconv(.c)`** — a Zig function-attribute making a function use the C calling convention so C/libbpf can call it. Required on every callback handed across the FFI boundary. (Ch. 11)

**callstack iid** — the interning id assigned to a whole captured call stack, so a `PerfSample` references the stack by one small integer instead of repeating frames. See **interning**, **iid**. (Ch. 11, 17)

**`catch |err|`** — Zig's syntax for handling the error case of an error union, binding the error value to `err`. Pairs with **`try`** (propagate) and **`orelse`** (the optional analogue). (Ch. 9)

**check** — the role of **`check.zig`**: a compile sentinel that re-references code which comptime would otherwise delete for the current target, forcing the compiler to type-check cross-platform code paths. (Ch. 9, 13)

**`check.zig`** — see **check**. The file that exists *only* to force analysis of comptime-stripped branches so a Linux build still catches errors in macOS-only code. (Ch. 13)

**`cmsghdr`** — the C control-message header used with `sendmsg`/`recvmsg` to pass ancillary data — here, an fd via **`SCM_RIGHTS`**. The trip-up: its layout has alignment padding you must respect with the `CMSG_*` macros, not hand arithmetic. (Ch. 14)

**collapsed stack** — see **folded stack**. (Ch. 8)

**`compact_sched`** — an `FtraceConfig` option that encodes scheduler events in a denser format to cut trace size, since sched events are extremely frequent. (Ch. 6)

**comptime** — Zig code that runs at *compile* time. It is how sismo selects per-OS implementations, computes tables, and dead-strips unsupported paths — all before the program runs. The trip-up: comptime-deleted code is never type-checked unless something (see **check.zig**) forces it. (Ch. 11, 13)

**comptime `builtin.os.tag`** — the comptime-known value naming the target OS, switched on to pick Linux vs macOS code paths. Because it's comptime, the untaken branch is removed entirely. (Ch. 9)

**comptime-known** — a value the compiler knows at compile time, so it can be used in `comptime` contexts (array sizes, switch over OS, `comptimePrint`). Contrast a runtime value, which can't. (Ch. 13)

**`comptimePrint`** — a Zig builtin that formats a string at *compile* time, used to build comptime-known messages and assertions (e.g. ABI size checks in the heap wire format). (Ch. 14)

**`config`** — the `perf_event_attr` field selecting *which* event within a `type` (e.g. which raw PMU encoding). Paired with **`type`**; together they name the event the counter measures. (Ch. 3)

**consumer** — see **Consumer**. (Ch. 8, 9)

**context switch** — the kernel swapping one thread off a CPU and another on. Each one is a `sched_switch` event — the moment sismo credits the outgoing thread's counters and the only window into off-CPU transitions. (Ch. 13)

**control channel** — the Unix socket the heap client and sismo use to negotiate attach and pass fds (via `SCM_RIGHTS`), as opposed to the high-volume **data channel** (the shm ring) that carries the actual allocation records. (Ch. 14)

**counter multiplexing** — when more events are requested than there are physical counters, the kernel time-shares them, running each only part of the time. The consequence is that raw counts are under-reported and must be corrected by **scaling**. (Ch. 2)

**counting mode** — perf usage where a counter just accumulates a total, read on demand. Contrast **sampling mode**, where the counter overflows every `sample_period` events and triggers a sample. sismo uses both. (Ch. 2)

**credit** — sismo's act, at each `sched_switch`, of attributing the counter deltas accumulated while a thread ran *to that thread* before it leaves the CPU. "Credit-all in sched_switch" is the design choice that makes per-thread counters correct across multiplexing. (Ch. 10)

**cross-platform mirror** — the book's name for sismo's design where one OS-agnostic data flow has two backend implementations (Linux ftrace, macOS kdebug) that *mirror* each other. (Ch. 13)

**custom build step** — a `build.zig` step with a hand-written `makeFn` that does work the standard steps don't — here, `CompileDbStep` emitting a compile-commands database. (Ch. 16)

**cycles** — the PMU event counting elapsed core clock cycles. The denominator of **IPC** and the default **survey** sampling event (period 1_000_003). (Ch. 2)

**data channel** — the shared-memory ring carrying high-volume allocation records from the heap client to sismo, distinct from the low-volume **control channel**. (Ch. 14)

**data linear address** — the virtual address of the *data* a sampled memory instruction touched (not the code address). PEBS/IBS records it; sismo carries it through `PERF_SAMPLE_ADDR` all the way to the `perf_sample` row, so a cache-miss sample says *which* address missed. (Ch. 3, 4, 10, 12)

**data source** — a Perfetto producer-side unit that emits one kind of data (CPU samples, sched, heap). sismo enables/disables them per platform; a missing one should degrade, not crash. See **datasource**. (Ch. 8, 9)

**datasource** — the Zig-side spelling of **data source** in sismo's record pipeline, where a `!?T` result lets an absent source flatten to a skipped optional rather than an error. (Ch. 9)

**derived, not decreed** — the book's recurring motto: when a constant looks magic, show the formula that computes it from real inputs and read it off, rather than asserting it. Applied to counter encodings (from CPUID), scaling factors, mask sizes, and load biases. (Ch. 2, 4, 11, 13, 14)

**dispatcher module** — a small Zig module that `@import`s and re-exports the correct per-OS implementation, so callers depend on the dispatcher, not the platform. The seam where comptime OS selection lives. (Ch. 13)

**dormant client** — see **dormant preload client**. (Ch. 14)

**dormant preload client** — sismo's heap dylib, preloaded into the target but *inert* until sismo attaches and flips its `enabled` flag (over the control channel). The trip-up: it's loaded at process start but does nothing — and costs almost nothing — until activated. (Ch. 14)

**double-mmap mirror** — mapping the same physical shm pages twice, back-to-back in virtual memory, so a ring buffer's wrap-around is invisible: a record that crosses the end reads contiguously through the mirror. Removes all wrap special-casing. (Ch. 14)

**eBPF (extended Berkeley Packet Filter)** — the kernel's sandboxed virtual machine: you ship restricted-C-compiled bytecode, the **verifier** proves it safe, the JIT compiles it, and it runs at kernel hooks. The "why ship code into the kernel" answer to doing measurement where the data already is. (Ch. 5)

**eight maps** — the count of BPF maps in sismo's `sched.bpf.c` (counters, last-values, per-thread state, config, events ringbuf, ksym maps, kstack scratch), each a deliberate map-type choice. (Ch. 10)

**errdefer** — Zig's `defer` that runs *only if the enclosing block returns an error*. The idiom for cleanup on the failure path (free what you allocated) without freeing on success. Distinct from plain `defer`, which always runs. (Ch. 11)

**error set** — Zig's enum-like set of possible error values a function may return, often inferred. The FFI bridge maps a C/Rust return code to one of these in a `switch`. (Ch. 15)

**error union** — Zig's `!T`: a value that is *either* a `T` or an error from some error set. You unwrap it with `try`, `catch`, or `if`. Distinct from an **optional** (`?T`), which is "a `T` or nothing" — no error payload. (Ch. 9, 15)

**error-union swallow at the edge** — the FFI discipline of *handling* (not propagating) errors right at the C boundary, because a C caller can't receive a Zig error. The error is turned into a return code or logged there. (Ch. 15)

**event** — a countable hardware occurrence (a cycle, an instruction, a cache miss) that a PMU counter is programmed to tally. The unit Chapter 2 is about. (Ch. 2)

**event group** — a set of perf events opened with a shared `group_fd` so the kernel schedules them on/off together. The reason: only co-scheduled counters give an exact ratio (like IPC) for the same window of time. (Ch. 3)

**exhaustive switch** — a Zig `switch` that must cover every case of its type (or use `else`), checked at compile time. The trip-up new Zig readers hit: you can't forget an enum case — it won't compile. (Ch. 1)

**extern struct** — a Zig struct with guaranteed C-compatible layout (field order, no reordering), used for any structure that crosses an ABI: the heap wire format, kernel structs. Distinct from a normal Zig struct, whose layout the compiler may choose. (Ch. 13, 14)

**feature detection by attempt** — sismo's strategy of *trying* to open a counter/sampler and handling failure, rather than maintaining a table of what each CPU supports. The PEBS fallback ladder is the canonical case. (Ch. 2, 4)

**field number** — the integer that identifies a protobuf field on the wire (combined with the wire type into a **tag**). The wire carries field numbers, not names, which is why the book writes `fieldname (field number) = value`. (Ch. 12)

**file descriptor** — the small integer the kernel returns to name an open resource. `perf_event_open` returns one per armed event; you `mmap` it, read it, and group events by passing one as `group_fd`. (Ch. 3)

**fix** — in this book, *the* fix: the real Linux BPF change landed on the sismo fork (commit 9b4db31) that made the profiler load on kernel 6.8 and follow forking servers. See **real_parent walk**, **masking the index**, **verifier**. (Ch. 18)

**fixed counters** — PMU counters hardwired to a specific event (cycles, instructions) and therefore *not* subject to programmable-counter contention. Contrast **programmable counters**, which you configure but must share. (Ch. 2)

**flame graph** — the visualization where each box is a stack frame, width is how many samples included it (population, *not* time order), and you read top-edge-down to find the hot leaves. The trip-up: x-axis is alphabetical/merged, not chronological. (Ch. 8)

**flamegraph** — spelling variant of **flame graph**. (Ch. 8, 19)

**flush** — the heap path's act of draining accumulated allocation records and emitting them as `ProfilePacket`s, done periodically and at stop rather than per-allocation. (Ch. 14)

**focus** — a sismo recording mode that drills into *one* specific event with precise hardware (e.g. L3-miss loads via PEBS, capturing the data address), as opposed to the broad **survey**. The "focus lens" metaphor. (Ch. 2, 4)

**focus lens** — the metaphor for **focus** recording: a narrow, high-resolution view of one event class, versus the survey's wide-angle. (Ch. 4)

**focus recording** — see **focus**. (Ch. 19)

**folded stack** — a call stack written as one line, frames joined by `;`, with a count — the textual input a flame graph is built from. Also called a **collapsed stack**. (Ch. 8)

**followers** — the non-leader events in a perf **event group**; they're scheduled together with the **leader** so their counts share a time window. See **leader**, **group leader**. (Ch. 2)

**foreign function interface** — the boundary across which Zig calls C/Rust and they call back. sismo's clean-FFI reflexes: opaque handles, error-set wrappers, `defer`-destroy. (Ch. 15)

**forking server** — a server that handles work in child processes (like `tpd_server`). The motivating case for the subtree fix: exact-pid profiling shows zero samples because the work runs in children. (Ch. 18, 19)

**frame count** — the number of frames `bpf_get_stack` actually returned, needed because the buffer is fixed-size and a stack may be shorter (or truncated). You iterate only the real frames. (Ch. 7)

**frame pointer** — a register (`rbp` on x86-64) holding the base of the current stack frame, forming a linked list of frames that makes unwinding trivial. The catch: optimizers reuse it unless told not to — hence sismo's `-fno-omit-frame-pointer`. (Ch. 7)

**frame pointers** — see **frame pointer**; the build requirement (`-fno-omit-frame-pointer`) that keeps the chain intact for unwinding. (Ch. 16)

**frame-pointer unwinding** — recovering the call stack by walking the `rbp` linked list, frame to frame. Cheap and simple; works only if frame pointers were kept. Contrast **DWARF**/`.eh_frame` unwinding, which works without them but is heavier. (Ch. 7)

**ftrace** — the kernel's built-in tracing framework that streams raw event records (notably `sched_switch`) out to userspace. Distinct from **eBPF**: ftrace emits records you process later; eBPF runs your program in-kernel. (Ch. 6)

**`getOrPut`** — the hash-map operation that looks up a key and, if absent, reserves a slot in one pass — the core of an interner (found→reuse iid, absent→assign new). Avoids the double-lookup of separate `get` then `put`. (Ch. 11)

**group leader** — the first event in an **event group**, whose `group_fd` the followers reference. Opening the leader first, then the followers against it, is what binds them into one scheduling unit. (Ch. 3)

**`group_fd`** — the `perf_event_open` argument that points a new event at an existing **group leader**, joining them into a co-scheduled group. Pass `-1` to start a new group. (Ch. 3)

**heapprofd** — Android/Perfetto's heap profiling daemon. sismo's heap path is *heapprofd-compatible* in wire format, so its `ProfilePacket`s drop into the same Perfetto schema. (Ch. 14)

**helpers** — the fixed set of kernel functions a BPF program is allowed to call (`bpf_get_stack`, `bpf_perf_event_read_value`, …). The trip-up: you can't call arbitrary kernel functions — only the helper allowlist. (Ch. 5)

**iid (interning id)** — the small integer that stands in for a repeated value (a string, a frame, a callstack) once it's been interned, so later packets reference it cheaply. See **interning**. (Ch. 8, 11, 12)

**image-relative address** — an address with the module's load base subtracted, so it's stable across runs despite ASLR and can be matched to on-disk symbols. Produced by subtracting **`base_avma`**. (Ch. 7)

**in-process service** — sismo hosting the Perfetto **Service** as a thread inside its own process instead of as the separate `traced` daemon — the architectural collapse of Perfetto's daemon fleet into one binary. (Ch. 9)

**inherit** — the `perf_event_attr` flag that makes an event automatically follow a process's children. The trip-up the fix navigates: sismo *doesn't* use `inherit` on Linux; it replicates the effect with a `real_parent` subtree walk in BPF, which differs subtly on reparented grandchildren. (Ch. 3, 18)

**instruction pointer** — the address of the instruction a CPU is (or was) executing — the `rip`/`pc` register. The raw datum every CPU sample starts from; **skid** is why the sampled one can be a few instructions off. (Ch. 1, 7)

**instructions** — the PMU event counting retired instructions. The numerator of **IPC**. (Ch. 2)

**instrumentation** — measuring by inserting counting/timing code at every function (compiler- or hand-inserted). Contrast **sampling**: instrumentation is exact but its overhead perturbs the very thing it measures (the **observer effect**), and it misses inlined code. (Ch. 1)

**interned-data** — see **`InternedData`**. The packet section holding the dictionary that **iid**s point into. (Ch. 12)

**interner** — the component that maps each unique value to a stable **iid**, backed by a hash map with `getOrPut`. sismo runs one on the worker thread for strings and callstacks. (Ch. 11)

**interning** — replacing repeated values with a small id sent once, shrinking a 30k-sample trace enormously. The trip-up: the reader must track incremental state (see the `SEQ_*` flags) to resolve ids. (Ch. 8, 11, 12)

**interning id** — see **iid**. (Ch. 8)

**interns** — the verb: the BPF program *interns* each kernel symbol/string (assigns it an id and emits it once). (Ch. 7, 10)

**interposes** — the verb for what the heap client does to `malloc`/`free`: it *interposes* its own wrappers in their place via `__interpose`. (Ch. 14)

**kallsyms** — the kernel's table mapping addresses to symbol names (`/proc/kallsyms`). sismo resolves kernel frames against it (in-kernel via `%pB`), which is KASLR-safe because it reflects the running kernel's actual layout. (Ch. 7)

**kdebug** — macOS's kernel tracing facility, the macOS analogue of Linux **ftrace**, feeding sismo's macOS scheduler reader. (Ch. 13)

**kernel lockdown** — a kernel security mode that can block BPF program load, surfacing as **EACCES** that masquerades as a perf-permission error. The book's named red herring. (Ch. 18, 19)

**leader** — the first/primary event opened in a counter **event group**, whose fd other events reference. sismo opens a leader per group and parks followers against it so ratios stay exact. See **group leader**, **followers**. (Ch. 2, 11)

**libbpf** — the userspace library that loads BPF objects, applies CO-RE relocations against the running kernel's BTF, creates maps, and attaches programs. sismo drives it through `@cImport`. (Ch. 5, 11)

**linked list** — the data structure frame pointers form: each frame stores the address of the previous frame, so unwinding is a pointer chase. (Ch. 7)

**loader** — the userspace half of the Linux CPU profiler (`linux_bpf_capture.zig`): it selects counters, loads the BPF object, opens the sampler, runs the ring-buffer worker, and interns stacks. The "drives the kernel program" side. (Ch. 11)

**lock-step** — the failure mode where a periodic sampler and a periodic workload share a frequency, so samples keep landing at the same phase and miss everything else. Why 99 Hz beats 100. See **lock-step aliasing**. (Ch. 1)

**lock-step aliasing** — the same phenomenon as **lock-step**, named as aliasing: the sample rate and workload rate beat together, aliasing the true distribution into a misleading one. (Ch. 2)

**lockdown** — see **kernel lockdown**. (Ch. 19)

**many-item pointers** — Zig's `[*]T`, a pointer to an unknown number of `T` (no length), used for C-style buffers and pointer arithmetic in the heap ring. Distinct from a **slice** (`[]T`), which carries a length. (Ch. 14)

**map** — a BPF key/value store shared between the BPF program and userspace (or between program runs). The only way BPF holds state across invocations. See the specific types: `TASK_STORAGE`, `PERCPU_ARRAY`, `RINGBUF`, `PERF_EVENT_ARRAY`, `LRU_HASH`. (Ch. 5, 10)

**maps** — see **map**. (Ch. 5)

**masking the index** — applying `i & (N-1)` so the verifier can *prove* an array index stays in bounds (and `barrier_var` to stop clang from optimizing the proof away). One of the three fixes; without it the verifier rejects the access as "off=768 out of bounds." (Ch. 18)

**memory ordering** — see **atomic memory ordering**. (Ch. 1, 11)

**mmap** — the syscall that maps a file/fd into your address space. sismo `mmap`s a perf event's fd to get the kernel's sample **ring buffer**, so samples stream in shared memory with no syscall per sample. (Ch. 3)

**multiplexes** — the verb form of **counter multiplexing**: the kernel *multiplexes* the events when they outnumber the counters. `read_advance` reads the value with its enabled/running times so it can undo this. (Ch. 2, 10)

**no reads of uninitialized memory** — one of the verifier's four safety properties: every byte read must have been written first. sismo's `dc = {}` zero-init exists to satisfy it (the `R9 !read_ok` rejection). (Ch. 5, 18)

**no_symbols** — the symbolization state for a frame whose module has no symbols available at all (stripped, missing file). Distinct from **unresolved** (lookup not yet done). (Ch. 15)

**observer effect** — measuring changes the measured. Instrumentation's overhead inflates and reshapes the timing it reports; the whole case for sampling is keeping the observer effect small enough to ignore. (Ch. 1)

**off-CPU** — time a thread spent *not* running (blocked, sleeping, runnable-but-waiting). A CPU sampler is blind to it by construction — you need scheduler tracing (`sched_switch`) to see it. (Ch. 6, 13)

**off-CPU profiling** — profiling that measures *why and how long* threads were off-CPU, reconstructed from scheduler events rather than samples. The complement of on-CPU profiling. (Ch. 1)

**on-CPU** — time a thread spent actually running. What a CPU sampler measures. (Ch. 6)

**on-CPU profiling** — profiling that measures where running threads spent their cycles, via PMU sampling. Contrast **off-CPU profiling**. (Ch. 1)

**`on_sched_switch`** — sismo's BPF program on the `sched_switch` tracepoint — "the accountant": at every context switch it reads counter deltas, applies scaling, and credits the outgoing thread. (Ch. 10)

**`on_tick`** — sismo's BPF `perf_event` program — "the photographer": on a counter overflow it captures the kernel + user stack, the counters, and (for focus) the data address, then writes a sample to the ring buffer. (Ch. 10)

**opaque type** — Zig's `opaque {}`, a type with unknown size/layout, used to hold a handle to something owned by the other side of an FFI (a Rust unwinder, a symbolizer). You only ever pass a pointer to it. (Ch. 15)

**`openSampler`** — the loader routine that opens the per-CPU sampling event, walking the **PEBS fallback ladder** (ask `precise_ip=2`, degrade) so it succeeds even where precise sampling is unavailable. (Ch. 4, 11)

**optional** — Zig's `?T`: a value that is either a `T` or `null`. Unwrapped with `orelse`, `if (x) |v|`, or `.?`. Distinct from an **error union** (`!T`): an optional's "absent" carries no error reason. (Ch. 2, 3, 9, 11)

**optional unwrap** — extracting the value from an optional (`orelse`, `if (opt) |v|`, `.?`), which forces you to handle the `null` case. (Ch. 11)

**optionals** — see **optional**. (Ch. 1, 11)

**orelse** — Zig's operator that supplies a fallback when an optional is `null` (`opt orelse default`, or `opt orelse return`). The optional counterpart of `catch` for error unions. (Ch. 9, 11)

**orelse continue** — the loop idiom `x orelse continue`: if the optional is null, skip to the next iteration. Used to drop samples that can't be processed without aborting the loop. (Ch. 11)

**orelse return** — `x orelse return`: bail out of the function on a null optional, often returning a default. (Ch. 11)

**overlays** — patches applied on top of an upstream dependency's tree during the build/bootstrap (e.g. to Perfetto), kept separate from sismo's own sources. See **patches**. (Ch. 16)

**patches** — diffs the build applies to external dependencies (Perfetto, toolchain) at bootstrap so they build in sismo's configuration. See **overlays**. (Ch. 16)

**per-CPU** — scoping a perf event or map to a single CPU. sismo opens its sampler **system-wide per-CPU** (one event per CPU) and filters to the target in BPF. Contrast **per-thread**. (Ch. 3)

**per-CPU array** — see **`PERCPU_ARRAY`**. (Ch. 10)

**per-CPU maps** — BPF maps with one copy per CPU to avoid cross-CPU contention; reading the logical value means aggregating across CPUs. (Ch. 5)

**per-thread** — scoping a perf event to one thread (it follows that thread across CPUs). Contrast **per-CPU**/**system-wide**; sismo chose system-wide-per-CPU plus a BPF filter instead. (Ch. 3)

**perf interrupt** — the hardware interrupt raised when a sampling counter overflows, which is what runs sismo's `on_tick` program. The mechanism that turns "N events elapsed" into "take a sample now." (Ch. 17)

**`perf_event` program** — the BPF program type attached to a perf event, run on counter overflow. sismo's `on_tick` is one. Distinct from the `tp_btf` program attached to a tracepoint. (Ch. 5)

**`perf_event_attr`** — the big descriptor struct you fill in and hand to `perf_event_open`: `type`, `config`, `sample_period`, `precise_ip`, sample format bits, scope flags. It *is* the arming of the PMU. (Ch. 3)

**`perf_event_open`** — see **`perf_event_open(2)`**. (Ch. 19)

**`perf_event_open(2)`** — the single Linux syscall that arms a PMU event: it takes a `perf_event_attr` plus pid/cpu scope and returns a **file descriptor**. Every counter and sampler in sismo's Linux path starts here. (Ch. 3)

**`perf_event_paranoid`** — the sysctl gating non-root access to perf events. Its value decides whether `perf_event_open` is allowed; on a locked-down box you run sismo as root instead of loosening it. (Ch. 19)

**`perf_sample`** — the `trace_processor` SQL table where CPU samples land (one row per sample: timestamp, cpu, callsite, and for focus the address). Where you query a sismo CPU profile. Distinct from **sched_slice** (off-CPU intervals). (Ch. 8, 12, 17)

**`pmu_events`** — the CPUID-resolved table of event encodings sismo loads to program the right counters for the detected CPU — *derived, not decreed*. (Ch. 2, 11)

**precise_ip** — the `perf_event_attr` knob (0–3) requesting precise sampling: higher asks for PEBS/IBS to record an exact instruction pointer instead of a skidded one. The trip-up: asking high can fail (KVM), so sismo degrades down a ladder. (Ch. 3, 4)

**preloading** — injecting a library into a target process before its own code runs (`DYLD_INSERT_LIBRARIES`/`LD_PRELOAD`), so it can interpose functions. The delivery mechanism for the dormant heap client. (Ch. 14)

**prepare** — an early phase of `sismo record` that sets up the session (config, buffers, data sources) before sampling begins. (Ch. 9)

**producers** — see **Producer**. (Ch. 9)

**profile** — the output of profiling: a structured attribution of resource use (CPU time, allocations) to code locations. In sismo, a `.pftrace` you open in Perfetto. (Ch. 1)

**profiler** — a tool that answers "where did the time (or memory) go" by attributing cost to code. sismo is the running example; the book's thesis frames a profiler as a *structured lie made cheap enough to be true*. (Ch. 1)

**profiling** — the activity of measuring where a program spends a resource. The two families: **sampling** (cheap, statistical) and **instrumentation** (exact, perturbing). (Ch. 1)

**programmable counters** — PMU counters you configure to count any supported event — but there are few of them, which forces **multiplexing** when you want more events than counters. Contrast **fixed counters**. (Ch. 2)

**protobuf** — Google's binary serialization format Perfetto traces use: fields encoded as `tag` + value, where tag packs a **field number** and **wire type**. sismo hand-encodes it in ~90 lines of Zig. (Ch. 12)

**protobuf-shadow** — the build gotcha where the system `libprotobuf-dev` headers shadow Perfetto's bundled protobuf, breaking the host-compiler build. The fix: move `/usr/include/google/protobuf` aside during the build. (Ch. 16, 19)

**read-stack callback** — the `callconv(.c)` function Zig hands the Rust unwinder so it can read bytes of the target's stack on demand during unwinding. The classic "Zig hands Rust a function Rust calls during the call." (Ch. 15)

**`read_advance`** — the BPF routine that reads a counter's current value *and* its enabled/running times, computes the delta since last read, and applies multiplexing **scaling**. The nine-line heart of correct counting. (Ch. 2, 10)

**real_parent walk** — the fix's subtree filter: from the sampled task, walk up `real_parent` to decide if it descends from the launched root, so a **forking server**'s children are profiled. Approximates perf's `inherit`; differs on reparented grandchildren. (Ch. 18)

**record** — the `sismo record` subcommand and its pipeline: set up the in-process service, enable data sources, run for a duration, write the `.pftrace`. The book's main path. (Ch. 9, 19)

**release/acquire handshake** — the protocol where a producer publishes data with a `.release` store and the consumer reads it with an `.acquire` load, guaranteeing the data is visible before the consumer acts on the published size/index. The heap ring's correctness rests on it. (Ch. 14)

**`resolveSampler`** — the loader routine that picks the sampling event for the chosen mode (survey cycles vs focus L3-miss-load) before `openSampler` opens it. (Ch. 11)

**restricted C** — the constrained C dialect BPF programs are written in: bounded loops, no arbitrary pointers, no unbounded memory — whatever the **verifier** can prove safe. It compiles to BPF bytecode. (Ch. 5)

**ring buffer** — a fixed-size circular buffer that streams records producer→consumer. sismo uses three flavors: the perf **mmap** ring (Ch. 3), the **BPF ring buffer** (Ch. 10), and the heap **shm** ring (Ch. 14). The trip-up: "ring buffer" alone is ambiguous — which one matters. (Ch. 3, 8, 10)

**role** — a tag on a perf event marking it **leader** vs **follower** within a group, modeled in sismo's Zig as a tagged-union/enum field. (Ch. 2)

**root** — running sismo with root privileges, required on Linux for BPF load and system-wide perf when lockdown/`perf_event_paranoid` would otherwise block it. The book's stance: run as root rather than loosen sysctls. (Ch. 19)

**runnable** — a `thread_state` value: the thread is ready to run but waiting for a CPU (scheduler latency). Distinct from **running** (on a CPU) and **sleeping** (blocked, not ready). (Ch. 6)

**running** — a `thread_state` value: the thread is currently executing on a CPU. (Ch. 6)

**sample period** — see **`sample_period`**. (Ch. 2)

**sample-target** — `sample_target.zig`, sismo's bundled guinea-pig workload used in Chapter 1 both to demonstrate profiling and as a gentle first Zig program. (Ch. 1)

**`sample_freq`** — the `perf_event_attr` field requesting samples at a target *frequency* (N per second), letting the kernel pick the period. The alternative to a fixed **`sample_period`**; sismo chooses a fixed period instead, for stable accounting. (Ch. 3)

**`sample_period`** — the `perf_event_attr` field setting how many events elapse between samples (sismo uses 1_000_003 cycles for the survey). A fixed count, not a rate. Contrast **`sample_freq`**. The odd prime resists lock-step aliasing. (Ch. 3)

**`sample_size`** — the number of bytes one Poisson-sampled heap record stands for, used to scale a recorded sample back up to its estimated true allocation weight. (Ch. 14)

**sampling** — measuring by periodically interrupting and recording the instruction pointer/stack, then treating the collected samples as a statistical estimate of where time went. Cheap and location-aware; the estimate's error shrinks as 1/√N. Contrast **instrumentation**. (Ch. 1)

**sampling interval** — the heap profiler's mean bytes-between-samples for Poisson sampling. A larger interval means fewer, coarser samples. Distinct from a CPU **sample_period** (events, not bytes). (Ch. 14)

**sampling mode** — perf usage where a counter overflows every `sample_period` and triggers a sample (vs **counting mode**, which just totals). The mode statistical profiling needs. (Ch. 2)

**scale** — the verb: to *scale* a multiplexed counter back up by `time_enabled/time_running` so it estimates the full-time count. See **scaling**. (Ch. 2, 10)

**scaling** — the multiplexing correction: `final = raw × time_enabled / time_running`. Without it, a counter that only ran 30% of the time under-reports by ~3×. The book's "one rule" of Chapter 2: trust a counter only as far as `running/enabled` approaches 1. (Ch. 2)

**`sched_slice`** — the `trace_processor` table of scheduler timeline intervals (a thread running on a CPU from t0 to t1). The off-CPU/timeline complement to **`perf_sample`** (point samples). (Ch. 6, 8)

**`sched_switch`** — the scheduler tracepoint fired when a CPU switches threads. The single most important sched event: it bounds each on-CPU interval and is where sismo credits counters. (Ch. 6, 13)

**`sched_wakeup`** — the tracepoint fired when a sleeping thread is made runnable on a CPU. Pairs with `sched_waking` to reconstruct wakeup latency. (Ch. 6)

**`sched_waking`** — the tracepoint fired when a thread is *marked* for wakeup (on the waker's CPU), slightly before `sched_wakeup`. The gap between them is part of scheduler latency. (Ch. 6)

**scheduler** — the kernel subsystem that decides which thread runs on each CPU. Off-CPU time is entirely the scheduler's doing, which is why scheduler tracepoints are the window into it. (Ch. 1, 6)

**scheduler latency** — the time a thread spent **runnable** but waiting for a CPU — delay caused by the scheduler/contention, not by the thread's own blocking. Reconstructed from `sched_waking`→`sched_switch`. (Ch. 6)

**scheduler trace** — sismo's third data source: an event-driven record of context switches and wakeups, the only source that reveals off-CPU time. (Ch. 13)

**`selectCounters`** — the loader routine that, given the CPUID-resolved `pmu_events`, chooses which counters to open into the group — *derived, not decreed*. (Ch. 11)

**sequence_flags** — the `TracePacket` field carrying the `SEQ_*` incremental-state flags that tell a reader whether a packet starts a fresh interning dictionary or depends on a prior one. (Ch. 12)

**service** — see **Service**. (Ch. 9)

**service-based model** — Perfetto's architecture of producers and consumers mediated by a central **Service** that owns the buffers. sismo collapses all three roles into one process. (Ch. 8)

**single binary** — sismo's defining shape: one executable plays Perfetto's service, producer, and consumer roles (plus the BPF, Rust, and C++ pieces) instead of a fleet of daemons. (Ch. 9)

**single-producer/single-consumer ring buffer** — a lock-free ring with exactly one writer and one reader, so coordination needs only a release-published write index and an acquire-read read index — no locks. The heap ring's design. (Ch. 14)

**sismo** — the profiler this book takes apart: a single-binary, multi-language (C/Zig/C++/Rust) sampling profiler that emits Perfetto traces, used throughout as the worked example. (Ch. 1)

**`sismo_hdr`** — the fixed header at the front of each record in sismo's BPF→userspace wire format, identifying the record type and size. (Ch. 10)

**`sismo_ksym_rec`** — the wire-format record carrying one interned kernel symbol (id + name), emitted as `SISMO_EVT_KSYM`. (Ch. 10)

**`sismo_sample_rec`** — the wire-format record carrying one CPU sample (stack ids, counters, data address) from the BPF program to the loader. (Ch. 10)

**skid** — the gap between where a sampling counter overflowed and where the instruction pointer is actually captured, caused by out-of-order execution and pipeline depth. It blurs attribution by a few instructions; **PEBS**/**IBS** fix it in hardware. (Ch. 3, 4)

**sleeping** — a `thread_state` value: the thread is blocked and not ready to run (waiting on I/O, a lock, a timer). Distinct from **runnable** (ready, waiting for CPU). (Ch. 6)

**slice** — Zig's `[]T`, a pointer-plus-length view of contiguous elements. The everyday container; distinct from a **many-item pointer** (`[*]T`, no length). (In Perfetto context, "slice" also means a timeline interval — disambiguate by chapter.) (Ch. 15)

**snapshot** — a point-in-time capture step in the record pipeline (e.g. of process state) that the trace references. (Ch. 9)

**spawn** — launching the target *as a child of sismo* so the `real_parent` subtree filter can follow it — the Linux substitute for `--pid`. See **`std.Thread.spawn`** for the unrelated Zig threading call. (Ch. 19)

**statistical profiling** — the formal name for sampling-based profiling: treat samples as a random draw from the true time distribution, with error shrinking as 1/√N. The mathematical license to believe a sampler. (Ch. 1)

**`std.Thread.spawn`** — Zig's standard-library call that starts a new OS thread running a given function. sismo uses it for the ring-buffer worker. (Distinct from the CLI sense of **spawn** above.) (Ch. 11)

**`std.atomic.Value`** — Zig's wrapper around an atomic variable, whose `load`/`store`/`fetch*` methods each take an explicit memory ordering. The exit/ack flags between sismo's main and worker threads are these. (Ch. 11)

**struct with default fields** — a Zig struct whose fields have default values, so an encoder can leave most unset and rely on the **omit-if-zero** pattern to skip them on the wire. The pattern behind the proto encoders. (Ch. 12)

**`struct {}` stub idiom** — defining an empty struct as a do-nothing implementation for an unsupported platform, so the comptime dispatcher always has *something* to select and the code still compiles everywhere. (Ch. 13)

**subtree** — the set of a launched process and all its descendants, the unit the Linux fix profiles (via the `real_parent` walk) so forking servers aren't empty. (Ch. 19)

**subtree filter** — the BPF check (`task_in_target_tree`) that admits a sample only if the running task is in the target **subtree**. The fix that makes forking servers non-empty. (Ch. 17)

**subtree membership** — whether a task descends from the launched root, decided by the bounded `real_parent` walk. The predicate behind the subtree filter. (Ch. 18)

**survey** — sismo's broad recording mode: sample on plain `cycles` (period 1_000_003) to see the whole program's CPU distribution, as opposed to the narrow **focus**. (Ch. 4, 17, 19)

**symbolization** — turning a captured address into a human name (function, file, line). The second half of stacks-and-symbols, governed by "symbolize where the symbols are": kernel frames in-kernel via kallsyms, user frames offline via build-id-matched ELF/Mach-O. Distinct from **unwinding** (recovering the addresses). (Ch. 7, 15)

**system-wide / per-task-per-cpu** — perf scoping that opens an event per CPU covering all tasks, vs an event per task per CPU. sismo opens **system-wide per-CPU** and narrows to the target in BPF. (Ch. 3)

**system-wide per-CPU** — sismo's chosen scope: one sampling event per CPU, all tasks, then filter to the target subtree in BPF — instead of `inherit` or per-thread events. (Ch. 3)

**tag** — in protobuf, the leading byte(s) of a field that pack its **field number** and **wire type** into one varint. The reader uses the tag to know what comes next. (Ch. 12)

**tagged union** — a union that carries a tag (enum) saying which variant is active, so an exhaustive `switch` can handle each safely. Zig's `union(enum)`. sismo's `Src` and event `role` are examples. The trip-up: it's a *discriminated* union — unlike C's bare union, the active field is tracked. (Ch. 2, 3, 11)

**task storage** — see **`TASK_STORAGE`**. (Ch. 5, 10)

**`task_in_target_tree`** — the BPF function implementing the **subtree filter**: a bounded walk up `real_parent` testing subtree membership. (Ch. 10)

**test-test-and-set** — the cheap-check-before-expensive-operation pattern: read (test) before attempting an atomic set, to avoid contended writes when the value is already what you want. Used in the heap ring's flag handling. (Ch. 14)

**the one rule of writing BPF** — Chapter 5's governing principle: write only what the **verifier** can prove safe — bound every loop, initialize every read, mask every index. The verifier is the real audience of BPF source. (Ch. 5)

**thread_state** — the `trace_processor` representation of a thread's scheduler state over time (running/runnable/sleeping), built from sched events. The off-CPU companion table. (Ch. 6)

**threadlocal** — Zig's `threadlocal var`, a variable with one instance per thread. The heap client uses it to avoid re-entering its own interposed allocator. (Ch. 14)

**timebase** — the clock/counter the sampler's period is expressed against (e.g. cycles), tying a sample's "every N" to a concrete event stream. (Ch. 10)

**`tp_btf` tracepoint** — a BPF program type attached to a tracepoint via **BTF**, giving typed access to the tracepoint's arguments (a "BTF-powered raw tracepoint"). sismo attaches `on_sched_switch` this way. More efficient and type-safe than the classic raw tracepoint. (Ch. 5, 10)

**trace buffers** — the in-memory ring buffers the Perfetto **Service** owns, into which producers write and from which the consumer drains. Sized in the `TraceConfig`. (Ch. 8)

**trace_processor** — Perfetto's engine that loads a `.pftrace` and exposes it as SQL tables (`perf_sample`, `sched_slice`, …). How sismo profiles are queried and (offline) symbolized. (Ch. 8)

**traced_probes** — Perfetto's ftrace-reading producer. sismo embeds it on a worker thread to drive Linux scheduler tracing in-process, rather than running the standalone daemon. (Ch. 6, 13)

**tracepoint** — a static instrumentation point compiled into the kernel (like `sched_switch`) that fires a named event with typed fields when hit. The hooks ftrace and `tp_btf` BPF programs attach to. (Ch. 6)

**try** — Zig's `try expr`: evaluate an error union and, on error, return it from the current function; otherwise yield the value. The propagate-up counterpart to `catch` (handle here). (Ch. 1, 9)

**two BPF programs** — sismo's kernel side is exactly two: `on_sched_switch` (the accountant) and `on_tick` (the photographer). Naming the count anchors the architecture. (Ch. 10)

**`type`** — the `perf_event_attr` field selecting the event *class* (hardware, software, raw, …); paired with **`config`** to name the specific event. sismo fills both from its `Src` tagged union. (Ch. 3)

**unmanaged** — Zig containers (`...Unmanaged`) that don't store an allocator; you pass it to each method. Smaller and more explicit; the trip-up is you must hand the *same* allocator every time. (Ch. 11)

**unresolved** — a frame whose symbol lookup simply hasn't run yet (pending the offline pass). Distinct from **no_symbols** (lookup ran, none exist). (Ch. 15)

**unwinding** — recovering the chain of caller addresses (the call stack) from a stopped thread, by walking frame pointers, DWARF CFI, or ORC. The "unwind where the memory is" half; distinct from **symbolization** (names). (Ch. 7)

**varint** — see **VARINT**. The lowercase form names the encoding routine in sismo's `ProtoWriter`. (Ch. 12)

**verifier** — the kernel component that statically proves a BPF program safe before it runs: bounded loops, no uninitialized reads, in-bounds memory, tracked register types/ranges. The trip-up the book repeats: a verifier rejection often surfaces as **EACCES** and looks like a permissions bug. (Ch. 5, 18)

**verifier-nullable** — a pointer the verifier insists *might* be null until you check it, forcing an explicit null test before any dereference. The reason BPF code is peppered with "if (!ptr) return" guards. (Ch. 18)

**wholesym** — the Rust symbolization library (part of the samply ecosystem) sismo links through its Rust bridge to turn build-id-matched modules' addresses into names offline. (Ch. 7, 15)

**wire format** — the exact byte layout of a structure as it crosses a boundary (BPF→userspace, heap-client→sismo, Zig→proto). sismo asserts these at compile time so both sides agree. (Ch. 10, 12, 14)

**wire type** — the 3-bit code in a protobuf **tag** saying how to read the value (`VARINT`=0, `LEN`=2, …). The reader needs it to know a field's byte shape without the schema. (Ch. 12)

**worker thread** — a non-main OS thread sismo runs a long-lived job on (the ring-buffer drain, the embedded service, traced_probes). The main thread coordinates them via atomics. (Ch. 11, 17)

**wrapping** — Zig's defined wrap-around arithmetic via the `+%`/`-%`/`*%` operators (and wrapping integer types), as opposed to the default operators that trap on overflow in safe builds. Used where overflow is intended (hashes, ring indices). (Ch. 1)
