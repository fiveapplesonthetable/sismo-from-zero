# Chapter 14 — Heap profiling

*Prerequisite: [Chapter 9 — The shape of sismo](09-the-shape-of-sismo.md). You've seen sismo's CPU and scheduling data sources, each born from a kernel that *wanted* to be sampled — the PMU overflows, ftrace tracepoints fire, and sismo only has to listen. Heap is different: nothing in the C library volunteers to tell you about `malloc`. This chapter delivers the third data source — how sismo gets a measurement probe **inside another process's allocator** without that process cooperating, how producer and consumer talk across a process boundary through a **lock-free shared-memory ring**, and how an allocation becomes a row in `heap_profile_allocation`. The worked example of the book's hardest Zig topic — **atomic memory orderings** — lives here, because the ring's correctness *is* its ordering protocol.*

All file citations are under `/home/zim/dev/sismo-test/sismo/src` on the macOS branch of the fork. Heap profiling is macOS-only today; the Linux `LD_PRELOAD` variant is planned. The Zig targets 0.16.

---

## 14.1 The problem heap profiling has to solve

CPU sampling had a free lunch: the hardware interrupts you. A timer or a PMU counter overflows, the kernel runs your eBPF program, and you read a stack you didn't have to ask for (Chapters [10](10-bpf-programs.md) and [11](11-bpf-loader-zig.md)). Heap allocation has no such interrupt. `malloc` is an ordinary function call in an ordinary user-space library; the kernel never sees most of them (a `malloc` that's satisfied from an existing arena never touches a syscall). So the obvious question is: **how do you observe every `malloc` in a process you didn't write?**

Imagine the naïve designs and watch them break:

1. **Poll the resident set size.** Read `/proc/PID/statm` or `task_info` in a loop. You learn the process's memory *grew* by 4 MB, but not *which call site* allocated it — you have a number with no stack. Useless for finding the leak.
2. **Instrument the source.** Wrap every `malloc` call in the target's code. Requires the source, a rebuild, and you'll still miss allocations inside libraries you don't control.
3. **`ptrace` the allocator.** Stop the target on every `malloc`, read its registers, continue. Correct, and catastrophically slow — a context switch per allocation turns a microsecond call into a millisecond one. You'd perturb the program you're trying to measure into a different program.

The technique that works is the one Linux's **heapprofd** uses, and sismo copies it deliberately: **preloading**. You inject a small shared library into the target *before its `main` runs*, and that library **interposes** the allocator — `malloc` calls land in your code first. Your code records the allocation, then calls the real `malloc` and returns its result. The target never knows. sismo's heap profiler is, end to end, a port of heapprofd's design to Zig and macOS, with the same sampling math, the same wire structs, and the same "emit on flush" lifecycle (`heap_wire.zig:5`, `heap_capture.zig:13`).

That gives us the shape of the whole chapter. Two processes:

- the **target**, carrying a **dormant preload client** that wakes up only when sismo attaches (`heap_preload_macos.zig`),
- the **orchestrator** (sismo itself), carrying the consumer that drains records and emits Perfetto packets (`heap_capture.zig`),

connected by two channels — a one-time **control channel** (a Unix socket that hands over a shared-memory file descriptor) and a high-bandwidth **data channel** (the shared-memory ring the descriptor names).

```
   TARGET PROCESS                          sismo ORCHESTRATOR
 ┌──────────────────────┐               ┌──────────────────────────┐
 │ app code             │               │ heap_capture worker      │
 │   malloc(64) ────────┼──┐            │   thread                 │
 │ heap_preload_macos   │  │  control   │                          │
 │  ┌────────────────┐  │  │  (Unix     │  ┌────────────────────┐  │
 │  │ malloc shim    │  │  └──socket)───┼─▶│ connectAndAttach   │  │
 │  │  sampler       │  │  SCM_RIGHTS   │  │  → shm fd           │  │
 │  │  beginWrite ───┼──┼────┐          │  └────────────────────┘  │
 │  └────────────────┘  │    ▼          │           │ beginRead    │
 └──────────────────────┘  ┌─────────────────────┐  │ endRead      │
                           │  shared-memory ring │◄─┘              │
                           │  (heap_ring_posix)  │  drain → unwind │
                           └─────────────────────┘  → ProfilePacket│
                                                    └──────────────┘
```

The rest of the chapter is each box.

---

## 14.2 The dormant preload client

The naïve way to load instrumentation is to *be always on*: hook `malloc`, always record. But sismo attaches to a target that may run for minutes before — or without ever — being profiled. A `malloc` shim that always captures a stack would tax every allocation forever. The design goal is therefore: **near-zero cost when not profiling, full capture when sismo attaches, and the switch flipped from outside the process.**

### Getting into the process: `DYLD_INSERT_LIBRARIES` and `__interpose`

On macOS, the dynamic loader honors the environment variable `DYLD_INSERT_LIBRARIES`: a colon-separated list of dylibs to load into a new process before it runs. sismo's `prepare`/`record` path sets it to `libsismo_heap.dylib` (the same library, built as a dylib at `build.zig`), so the target launches with sismo's code already mapped in (`heap_preload_macos.zig:6`).

Being *loaded* isn't enough; sismo's `malloc` has to *replace* the target's. macOS's dyld provides exactly this through a special section. You register a pair of function pointers — `{ replacement, original }` — in the `__DATA,__interpose` section, and dyld rewrites every call to `original` in the image to land in `replacement` instead:

```zig
// src/heap_preload_macos.zig:354
const InterposePair = extern struct {
    new_func: *const anyopaque,
    orig_func: *const anyopaque,
};

export const sismo_interpose_malloc linksection("__DATA,__interpose") =
    InterposePair{
        .new_func = @ptrCast(&sismoMallocShim),
        .orig_func = @ptrCast(&malloc),
    };
```

Two pieces of Zig do real work here. `linksection("__DATA,__interpose")` places this constant in the exact section dyld scans — Zig exposes the linker's section directive directly. And `export` gives the symbol C linkage and external visibility so the loader can find it. The `extern struct` guarantees C field order: dyld reads `new_func` first, `orig_func` second, and a Zig-reordered layout would silently break interposition (Chapter [13](13-cross-platform.md) introduced `extern struct`; here it's load-bearing for an *Apple* ABI rather than a wire format).

The same trick installs a constructor. dyld runs every function pointer in `__DATA,__mod_init_func` before any other code in the image — that's where the listener thread is spawned:

```zig
// src/heap_preload_macos.zig:249
export const sismo_heap_ctor linksection("__DATA,__mod_init_func") =
    &moduleInit;
```

### The dormant switch: one acquire-load

`moduleInit` spawns a **listener thread** and returns. The thread binds a socket and blocks on `accept` — it is doing nothing until sismo connects. Crucially, the shim's state starts disabled. Here is the entire fast path of the interposed `malloc`:

```zig
// src/heap_preload_macos.zig:289
fn sismoMallocShim(size: usize) callconv(.c) ?*anyopaque {
    // FAST PATH: dormant. One acquire-load + branch.
    if (!g_enabled.load(.acquire)) return malloc(size);
    ...
```

When sismo hasn't attached, profiling an allocation costs *one atomic load and one branch* — call it a nanosecond. `g_enabled` is a `std.atomic.Value(bool)` (`heap_preload_macos.zig:138`); the listener thread flips it to `true` only after a successful attach. This is the **dormant client** pattern: the instrumentation is permanently present but charges nothing until summoned. (We'll justify the `.acquire` on that load in §14.5 — it's not decoration; it's what makes the published ring pointer safe to read.)

> Note: the shim must not recurse into itself. The capture path allocates (the listener thread's `pthread_create`, the ring's `mmap`), and those allocations would re-enter the shim. A `threadlocal var in_capture: bool` guards against it — if we're already inside a capture, fall through to the real `malloc` (`heap_preload_macos.zig:49`, checked at `:295`). `threadlocal` gives each thread its own copy, so one thread capturing doesn't suppress another's.

### Sampling, not recording everything

Even when enabled, recording *every* `malloc` would be too expensive and would drown the ring. heapprofd's answer — copied verbatim — is **Poisson sampling** by byte mass. Each thread keeps a countdown drawn from an exponential distribution with mean equal to the **sampling interval** (4 KiB by default); every allocation decrements the countdown by its size, and when it crosses zero the allocation is *sampled* with a weight that makes it an unbiased estimate of the bytes it stands in for (`heap_preload_macos.zig:60`, the `Sampler` struct). The recorded `sample_size` is `sampling_interval × num_crossings`; allocations larger than the interval are always sampled at their true size (`:91`). The statistical logic is the same √N intuition as CPU sampling from [Chapter 1](01-what-a-profiler-is.md), applied to bytes instead of time.

The payoff is in the shim's ordering: the sampling decision happens *before* the stack is captured, so an unsampled allocation pays only the countdown decrement — sub-nanosecond while the countdown stays positive (`heap_preload_macos.zig:304`).

---

## 14.3 Capturing the allocation: registers and a slab of stack

When an allocation *is* sampled, the shim needs to record enough for the orchestrator to later reconstruct the call stack. But the shim runs in the *target's* address space and must be fast — it cannot run a full unwinder. So it does the minimum: snapshot the registers that anchor a stack walk, plus a raw copy of the stack memory, and let the orchestrator do the expensive unwinding offline.

```zig
// src/heap_preload_macos.zig:273
inline fn captureUserSnapshot() RegBlockArm64 {
    const pc: u64 = @returnAddress();
    const our_fp_addr: usize = @frameAddress();
    const our_fp: *const [2]u64 = @ptrFromInt(our_fp_addr);
    return .{
        .pc = pc,
        .fp = our_fp[0], // user's saved fp
        .lr = our_fp[1], // user's saved lr
    };
}
```

`@returnAddress()` and `@frameAddress()` are Zig builtins that read the current frame's return address and frame-pointer slot. On arm64 the calling convention saves the caller's frame pointer and link register as a pair at `fp[0..16]`, so one dereference recovers the user's `fp` and `lr` — the anchors a frame-pointer walk needs (recall the frame-pointer unwinding from [Chapter 7 — Stacks and symbols](07-stacks-and-symbols.md), and note why sismo builds with `-fno-omit-frame-pointer`). The shim then copies a fixed **8 KiB stack snapshot** upward from the stack pointer:

```zig
// src/heap_preload_macos.zig:340
const snapshot_dst: [*]u8 = s.ptr + @sizeOf(wire.AllocMetadata);
const snapshot_src: [*]const u8 = @ptrFromInt(user_sp);
@memcpy(snapshot_dst[0..STACK_SNAPSHOT_BYTES], snapshot_src[0..STACK_SNAPSHOT_BYTES]);
```

Two `[*]u8` **many-item pointers** (Chapter [13](13-cross-platform.md)) — one into the ring slot, one into the target's live stack — sliced to `[0..8192]` and `@memcpy`'d. 8 KiB is heapprofd's default: enough for most call chains, bounded so the per-record cost stays fixed (`heap_preload_macos.zig:255`). The orchestrator later feeds these raw bytes plus the saved registers to framehop (the Rust unwinder of [Chapter 15](15-symbolization-rust-bridge.md)) to walk the real stack — `walkSnapshot` at `heap_capture.zig:451`. The shim has done no symbolization, no unwinding, no allocation of its own: it captured registers, copied stack, published, returned.

---

## 14.4 The wire format: ABI as a compile-time assertion

The shim writes a record; the orchestrator, in a *different process*, reads it. They share no Zig type system at runtime — only bytes in shared memory. The obvious question: **what guarantees the reader interprets the bytes the writer wrote?** The answer is an `extern struct` whose size is checked at compile time on both sides.

```zig
// src/heap_wire.zig:43
pub const AllocMetadata = extern struct {
    sequence_number: u64 align(8),
    alloc_size: u64 align(8),
    sample_size: u64 align(8),
    alloc_address: u64 align(8),
    stack_pointer: u64 align(8),
    clock_monotonic_coarse_ts: u64 align(8),
    register_data: [MAX_REGISTER_DATA_BYTES]u8 align(8),
    heap_id: u32 align(8),
    arch: Arch,
};
```

Every field carries an explicit `align(8)`, and the whole struct is `extern` so Zig must lay it out in declaration order with C rules — no reordering for packing, no surprises across Zig versions. The record discriminator and the architecture tag are `enum`s with explicit integer backings (`RecordType` is `enum(u64)` at `heap_wire.zig:18`, `Arch` is `enum(u32)` at `:31`) so they too have a fixed wire width. This is the same enum-backing-for-ABI idiom from [Chapter 13](13-cross-platform.md), now serving cross-*process* rather than cross-*OS* compatibility.

The guarantee is enforced, not hoped for. A `comptime` block asserts the exact byte size, and the build fails if it ever drifts:

```zig
// src/heap_wire.zig:86
comptime {
    if (@sizeOf(AllocMetadata) != 328) {
        @compileError(std.fmt.comptimePrint(
            "AllocMetadata must be 328 bytes for ABI stability, got {d}",
            .{@sizeOf(AllocMetadata)},
        ));
    }
    ...
```

This is the **derived, not decreed** principle inverted: instead of computing a constant, we *pin* one and let `@compileError` catch any change. The comment even shows the arithmetic — `6 × u64 = 48; register block 272; heap_id+arch = 8; total 328` (`heap_wire.zig:87`). If a future edit adds a field or changes an alignment, `@sizeOf` shifts, the comparison fails, and the compiler refuses to build a binary that two processes would disagree about. `comptimePrint` builds the error message at compile time so it names the *actual* wrong size. This is the strongest form of an ABI contract a language can offer: a layout mismatch is a compile error, not a runtime corruption.

> **The one rule of this chapter:** *two processes that share memory share an ABI, and the ABI must be a compile-time fact, not a runtime hope.* Every shared struct here is `extern`, every field is explicitly aligned, and every size is asserted in a `comptime` block. Break that and you don't get a crash you can debug — you get a `sequence_number` read as half of one field and half of the next.

---

## 14.5 The lock-free ring: the worked example of memory orderings

Now the heart. The shim (producer) and the orchestrator's worker (consumer) live in different processes; the only thing they share is the mapped shared-memory region. There is no lock you can hold across a process boundary for free, and the producer is on a latency-critical path inside someone else's `malloc`. So the data channel is a **single-producer/single-consumer ring buffer** synchronized entirely by **atomic operations with explicit memory orderings**. Getting those orderings right *is* the correctness of the whole subsystem — which makes this the place to actually understand them.

### The double-mmap mirror

First, a layout trick worth seeing. A ring buffer wraps: a record near the end spills past `ring_size` and continues at offset 0. Normally you'd write split-record handling everywhere. sismo avoids it by mapping the data region **twice, back to back**, both backed by the same shared-memory pages:

```
 [ MetadataPage (1 page) ][ data (ring_size) ][ data MIRROR (ring_size) ]
                          └────────── same shm pages ──────────┘
```

A record that starts 16 bytes before the end of the first copy simply continues into the mirror — which is *physically the same memory* as the start of the ring. From the writer's and reader's point of view, every record is contiguous; the wrap never appears in any code (`heap_ring_posix.zig:4`). The cost is one extra `mmap`. The implementation reserves the address range with a `PROT_NONE` anonymous mapping, then drops two `MAP_FIXED` mappings of the same fd into it — meta+data at offset 0, mirror at offset `page_size` (`heap_ring_posix.zig:150`). The reserve-then-fix dance is why a single `mmap` won't do: you need both views at *known adjacent* addresses.

### One record, four orderings

The synchronization contract for a single record is exactly two memory accesses on each side, and the whole protocol fits in one sentence per side. The writer reserves a slot under the spinlock, writes the payload, then **release-stores** the size. The reader **acquire-loads** the size; a size of `0` means *not published yet, try later*. Here is publication:

```zig
// src/heap_ring_posix.zig:285
pub fn endWrite(self: *RingBuffer, slice: []u8) void {
    _ = self; // method form for API symmetry with beginWrite
    const size_field: *u32 = @ptrCast(@alignCast(slice.ptr - HEADER_BYTES));
    @atomicStore(u32, size_field, @intCast(slice.len), .release);
}
```

And here is observation:

```zig
// src/heap_ring_posix.zig:296
pub fn beginRead(self: *RingBuffer) ?[]const u8 {
    const rd = self.meta.read_pos;
    const wr = @atomicLoad(u64, &self.meta.write_pos, .acquire);
    if (rd >= wr) { ...; return null; }

    const rd_ptr = self.data + (rd & self.size_mask);
    const slot_size_field: *u32 = @ptrCast(@alignCast(rd_ptr));
    const size = @atomicLoad(u32, slot_size_field, .acquire);
    if (size == 0) { ...; return null; } // reserved, not yet published
    ...
```

Now the actual teaching. An **atomic memory ordering** answers: *when one thread's atomic write becomes visible to another thread's atomic read, what happens to all the surrounding non-atomic memory?* The CPU and compiler are free to reorder ordinary loads and stores; orderings put up fences around the atomic ones.

- **`.release`** on a store means: *every memory write this thread did before this store is visible to anyone who later acquire-loads this same location.* It's a one-way fence — nothing before it can move after it.
- **`.acquire`** on a load means: *every memory write the releasing thread did before its release-store is visible to me after this load.* Nothing after it can move before it.
- **`.monotonic`** (Zig's name for C++'s *relaxed*) means: *atomic, but no ordering promise about surrounding memory.* Use it when the value is self-contained — a counter — and you don't care what else became visible.

Pair them and you get the **release/acquire handshake**: the writer's payload bytes (ordinary `@memcpy` into the slot) are guaranteed visible to the reader *the instant* the reader's `.acquire` load of the size sees the writer's `.release` store of the size. The size field is doing double duty — it's both the record length *and* the publication flag. No mutex, no syscall, no per-byte ordering. This is exactly why a `size == 0` reader bails: the slot was reserved (under the spinlock, `write_pos` already advanced) but the payload hasn't been released yet, so reading it would be reading uninitialized bytes (`heap_ring_posix.zig:307`). Acquire-loading a `0` and giving up preserves FIFO ordering and never reads a torn record.

The same handshake governs the *positions*. `beginWrite` acquire-loads `read_pos` to know how much space the reader has freed (`heap_ring_posix.zig:259`); `beginRead` acquire-loads `write_pos` to know how far the writer has advanced (`:298`); `endRead` release-stores the new `read_pos` so the writer's next acquire-load sees the reclaimed space (`:318`). Four atomic accesses, two release/acquire pairs, and a single-producer/single-consumer ring is correct across a process boundary.

### Why the counters can be sloppy — and the spinlock can't

Not every atomic needs a fence, and reading off which is which is the real skill. The diagnostic counters use `.monotonic`:

```zig
// src/heap_ring_posix.zig:233
_ = @atomicRmw(u64, &self.meta.failed_spinlocks, .Add, 1, .monotonic);
```

That's a read-modify-write — `@atomicRmw` with `.Add` — but it's just a tally. Nobody draws conclusions about *other* memory from its value, so `.monotonic` (atomic increment, no fence) is correct and cheaper. Contrast the spinlock, which protects a critical section and therefore *must* fence:

```zig
// src/heap_ring_posix.zig:223
fn lock(self: *RingBuffer) void {
    while (true) {
        if (@atomicLoad(u32, &self.meta.spinlock, .monotonic) == 0) {
            if (@atomicRmw(u32, &self.meta.spinlock, .Xchg, 1, .acquire) == 0) return;
        }
        ...
fn unlock(self: *RingBuffer) void {
    @atomicStore(u32, &self.meta.spinlock, 0, .release);
}
```

This is **test-test-and-set**: a cheap `.monotonic` load to peek, then an `.acquire` exchange to actually claim the lock (so everything the *previous* holder did is visible to us), and an `.release` store to drop it (so everything *we* did is visible to the next holder). The acquire/release here is the same handshake as the ring, applied to a mutual-exclusion flag instead of a data slot. `std.atomic.spinLoopHint()` on the contended path tells the CPU to back off rather than burn the pipeline (`:234`).

The reason all of this is worth dwelling on: orderings are the one place where a wrong choice produces a bug that passes every test, runs fine for months, and corrupts data only under load on a CPU with a weaker memory model than your laptop. The ring's source documents its ordering rules inline (`heap_ring_posix.zig:266-289`) precisely because they are load-bearing and invisible. If you internalize one piece of Zig concurrency from this book, make it the release/acquire handshake — and this ring is the place it's written down plainly.

---

## 14.6 The control channel: passing a file descriptor across processes

The ring lives in shared memory created by the orchestrator — but the target process needs to map *the same* memory. A file descriptor is a per-process integer; fd 7 in sismo means nothing in the target. So the obvious question: **how do you give another process a handle to your shared memory?** The Unix answer is **SCM_RIGHTS** — ancillary data on a Unix-domain socket that the kernel translates into a *new fd in the receiver* pointing at the *same* kernel object.

The choreography (`heap_protocol_posix.zig`): the dormant client binds a per-PID Unix socket at `/tmp/sismo-heap-{pid}.sock` and blocks on `accept` (`listenForAttach`, `:119`). sismo's worker creates the shm ring, then connects and sends one message — a fixed `AttachConfig` header plus the shm fd as ancillary data:

```zig
// src/heap_protocol_posix.zig:218
const cmsg_len_ptr: *u32 = @ptrCast(@alignCast(&cbuf[0]));
cmsg_len_ptr.* = @intCast(CMSG_DATA_OFFSET + @sizeOf(c_int));
const cmsg_level_ptr: *c_int = @ptrCast(@alignCast(&cbuf[4]));
cmsg_level_ptr.* = std.c.SOL.SOCKET;
const cmsg_type_ptr: *c_int = @ptrCast(@alignCast(&cbuf[8]));
cmsg_type_ptr.* = std.c.SCM.RIGHTS;
const fd_ptr: *c_int = @ptrCast(@alignCast(&cbuf[CMSG_DATA_OFFSET]));
fd_ptr.* = shm_fd;
```

`SCM_RIGHTS` is a kernel feature: when this `cmsghdr` rides along on a `sendmsg`, the kernel duplicates the named fd into the receiving process. There is no portable C struct for the control buffer with a predictable layout, so sismo builds the `cmsghdr` **by hand, byte offset by byte offset** — `cmsg_len` at byte 0, `cmsg_level` at 4, `cmsg_type` at 8, the fd just past the aligned header (`heap_protocol_posix.zig:35`, `CMSGHDR_BYTES = 12` on Darwin). Each `@ptrCast(@alignCast(...))` reinterprets a slice of the raw buffer as the right scalar type — the **cast zoo** of [Chapter 11](11-bpf-loader-zig.md) in service of POSIX ancillary data. The `msghdr` itself wires the config payload (`iov`) and the control buffer (`control`) together for one `sendmsg` (`:227`).

On the client side, `acceptAndReceive` does the mirror: a `recvmsg` whose `iovec` collects the `AttachConfig` and whose control buffer catches the fd, then it reads the fd out of `cbuf[CMSG_DATA_OFFSET]` (`heap_protocol_posix.zig:142`). The received fd, valid in the *target's* process, is handed to `RingBuffer.attach`, which maps the same pages the orchestrator created (`heap_preload_macos.zig:174`, calling `ring.RingBuffer.attach`). Now both processes see one ring.

Two design touches worth the cite. The shm is `shm_open`ed and immediately `shm_unlink`ed, making it **anonymous** — it has no name in the filesystem; only the fd keeps it alive, and that fd is exactly what SCM_RIGHTS passes (`heap_ring_posix.zig:112`). And the socket path is hardcoded under `/tmp` rather than `$TMPDIR` so that a `sudo`-run sismo (root's `$TMPDIR` differs) can still find a socket the target created under the launching user (`heap_protocol_posix.zig:77`). Receiving the fd and flipping `g_enabled` to `true` is the moment the dormant client wakes (`heap_preload_macos.zig:189`) — and the `.release` store there is what makes the freshly-published `g_rb` pointer safe for the shim's `.acquire` load back in §14.2.

---

## 14.7 Emit on flush: from records to a ProfilePacket

The orchestrator's worker thread does the heavy lifting the shim refused to: `task_for_pid`, image enumeration, building a framehop unwinder and a wholesym symbolizer, then looping on the ring (`heap_capture.zig:225`, `workerEntry`). For each record it `walkSnapshot`s the saved registers + stack bytes into a real PC list, then aggregates by top frame into a hash map keyed on the call site (`processRecord`, `heap_capture.zig:438`) — many allocations from the same line collapse into one `AllocStats { count, total_size, pcs }`.

The subtle part is *when* it emits. Perfetto's data-source lifecycle has start, stop, and **flush** callbacks; flush fires periodically *and* once before each stop. sismo emits the heap profile on **flush**, not stop — matching heapprofd, and letting a long session produce intermediate snapshots without ending (`heap_capture.zig:13`). On a flush the worker catches up on the ring, stamps the snapshot timestamp *at the moment it stops reading* (not after the slow symbolize+encode, which would misplace every sample in the table by tens of milliseconds), then builds and emits the packet (`heap_capture.zig:354-369`).

`buildTraceData` interns strings, mappings, frames, and callstacks into the per-snapshot tables, symbolizing each unique PC once via wholesym (`heap_capture.zig:527`). `heap_emit.zig` encodes those into a Perfetto **ProfilePacket** using the legacy Android-Q embedded-interned-table layout — because that's the only layout trace_processor's profile parser reads (`heap_emit.zig:8`). The result lands in the `heap_profile_allocation` table, queryable with the same SQL and renderable as the same flame graph as CPU samples (Chapter [8](08-flamegraphs-and-perfetto.md)) — the whole reason sismo emits Perfetto rather than inventing a heap format. The encoders themselves are the protobuf-by-hand machinery of [Chapter 12](12-proto-encoding.md); heap reuses it wholesale.

Detach is symmetric: when the session stops, the worker closes the control connection. The target's listener thread sees EOF on that fd — its only liveness signal — flips `g_enabled` back to `false`, tears down the ring, and returns to `accept`, dormant again (`heap_preload_macos.zig:201-219`). A brief settling pause lets any in-flight `malloc` finish writing before the final drain (`heap_capture.zig:381`).

---

## 14.8 Why this is macOS-only today

`PlatformCaps.supports_heap = builtin.os.tag == .macos` (`cmd_record.zig:529`), and the comptime guards at the top of every heap module enforce it: `heap_preload_macos.zig:29` `@compileError`s anywhere but macOS, and the protocol/ring split into `_posix` and `_windows` files behind a dispatcher (`heap_protocol.zig:16`) the way Chapter [13](13-cross-platform.md) showed for scheduling. The pieces that are genuinely portable — the wire structs (`heap_wire.zig`), the emitter (`heap_emit.zig`), the POSIX ring and control channel — are already OS-agnostic or POSIX-shared; the missing piece is a Linux `LD_PRELOAD` interpose front-end (Linux uses `LD_PRELOAD` and symbol override rather than dyld's `__interpose`). The architecture is built for it; the front-end just isn't written yet. That's the honest state: a complete macOS heap profiler whose orchestrator, ring, and emit path will carry over unchanged, waiting on one platform shim.

---

## 14.9 What you now know

- A profiler observes `malloc` by **preloading** a shared library and **interposing** the allocator — `DYLD_INSERT_LIBRARIES` + a `__DATA,__interpose` pair on macOS — so calls land in your code first (`heap_preload_macos.zig:359`).
- The **dormant client** costs one **acquire-load** + branch when not profiling; sismo flips a `g_enabled` atomic on attach to wake it (`heap_preload_macos.zig:289`).
- The shim captures the cheap anchors — `@returnAddress`/`@frameAddress` registers plus an **8 KiB stack snapshot** — and defers real unwinding to the orchestrator (`heap_preload_macos.zig:273`).
- Cross-process correctness rests on an **ABI as a compile-time fact**: `extern struct`s with explicit `align`, sizes pinned by `comptime` `@compileError` (`heap_wire.zig:86`). That's the one rule of the chapter.
- The data channel is a **single-producer/single-consumer lock-free ring** with a **double-mmap mirror**, synchronized by the **release/acquire handshake**: the writer `.release`-stores the record size, the reader `.acquire`-loads it; `.monotonic` is reserved for self-contained counters (`heap_ring_posix.zig:285`, `:296`). This is the book's worked example of **memory orderings**.
- The control channel passes the shm **file descriptor** across processes with **SCM_RIGHTS** on a Unix socket, the `cmsghdr` built by hand (`heap_protocol_posix.zig:218`).
- The orchestrator unwinds, aggregates by call site, and **emits on flush** a Perfetto **ProfilePacket** into `heap_profile_allocation` (`heap_capture.zig:438`, `heap_emit.zig:8`).

The shim captured raw PCs and a slab of stack bytes; the orchestrator turned them into names. *How* — how framehop walks a borrowed stack and wholesym resolves an address to `Foo::bar`, across three languages — is the next chapter.

[« Chapter 13 — Scheduling and the cross-platform mirror](13-cross-platform.md)  ·  [Chapter 15 — Symbolization and the Rust bridge »](15-symbolization-rust-bridge.md)
