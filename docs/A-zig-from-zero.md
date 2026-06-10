# Appendix A — Zig from zero, the systematic track

*Prerequisite: none, but every section points back into a numbered chapter. The main book teaches Zig **just-in-time** — each construct arrives in the chapter where sismo first needs it, so you learn `comptime` while reading the build system and atomics while reading the heap ring. This appendix inverts that. It teaches the same language **systematically**, in dependency order, as a standalone track — and every concept still lands on the exact `file:line` in sismo where you can watch it do real work. It closes with a **Zig-0.16 gotcha sheet**: the dozen places where a tutorial written for an older Zig will lie to you.*

All citations are against the sismo tree at `/home/zim/dev/sismo-test/sismo`. sismo targets **Zig 0.16** — `build.zig.zon:8` pins `minimum_zig_version = "0.16.0"` — and 0.16 moved several things that most Zig tutorials still teach the old way. Read §A.14 before you trust any other Zig material.

> Citations are against the tree at time of writing. Line numbers drift; the quoted function or symbol is the reliable anchor. If a number is a line or two off, search for the symbol.

---

## A.0 How to read this appendix

Two audiences, two paths through the same fourteen sections.

- **"I want Zig, systematically."** Read A.1 → A.14 in order. Each section is self-contained, opens with the naïve question, shows the minimum sismo snippet that answers it, and reads the code back. You never need the surrounding chapter — but the cross-reference is there when you want the profiling context that motivated the code.
- **"I hit a construct in a chapter and want the deep version."** Jump straight to the section. The table below is the index.

| § | Concept | First taught in | Richest sismo anchor |
|---|---|---|---|
| A.1 | **Allocators** (explicit, no GC) | [Ch 9](09-the-shape-of-sismo.md) | `proto_writer.zig:26-33` |
| A.2 | **Optionals** (`?T`, `orelse`, `.?`) | [Ch 9](09-the-shape-of-sismo.md) | `sismo.zig:69-72` |
| A.3 | **Error handling** (`!T`, `try`, `catch`) | [Ch 9](09-the-shape-of-sismo.md) | `unwinder.zig:47-54` |
| A.4 | **Structs** (methods, defaults, literals) | [Ch 12](12-proto-encoding.md) | `proto_writer.zig:25-33` |
| A.5 | **Slices, arrays, strings, sentinels** | [Ch 12](12-proto-encoding.md) | `sismo.zig:74` |
| A.6 | **Enums & tagged unions** | [Ch 2](02-the-pmu.md) | `focus_presets.zig:22-39` |
| A.7 | **`defer` / `errdefer`** | [Ch 11](11-bpf-loader-zig.md) | `cmd_record.zig:629-631` |
| A.8 | **`comptime`** | [Ch 13](13-cross-platform.md) | `linux_bpf_capture.zig:37-39` |
| A.9 | **`extern struct` & wire ABI** | [Ch 14](14-heap-profiling.md) | `heap_wire.zig:18-22` |
| A.10 | **C interop & the cast zoo** | [Ch 11](11-bpf-loader-zig.md) | `linux_bpf_capture.zig:27-35` |
| A.11 | **Concurrency & atomics** | [Ch 14](14-heap-profiling.md) | `heap_ring_posix.zig:266-289` |
| A.12 | **The standard library you'll actually meet** | [Ch 11](11-bpf-loader-zig.md) | `linux_bpf_capture.zig:320-352` |
| A.13 | **`build.zig` is a Zig program** | [Ch 16](16-the-build-system.md) | `build.zig:276-337` |
| A.14 | **The Zig-0.16 gotcha sheet** | — | — |

The teaching order is real: each section uses only constructs from the sections above it. If you read straight down, nothing is forward-referenced.

> **The one rule of this appendix.** Zig has *no hidden control flow and no hidden allocation*. There is no garbage collector, no exceptions, no operator overloading, no constructor that runs behind your back. Every allocation passes through an `Allocator` you handed in; every error is a value you can see in the type; every cleanup is a `defer` you wrote. Once you internalize that the language hides nothing, the rest is vocabulary.

---

## A.1 Allocators: there is no `malloc`

The obvious question for a C programmer: *where's `malloc`?* There isn't one. Zig has no global heap and no garbage collector. Every function that needs to allocate takes an `std.mem.Allocator` parameter — a vtable you pass in — and the caller decides where the memory comes from. This is the single most distinctive thing about the language, so meet it first.

A type that owns a growable buffer stores the allocator and threads it back in:

```zig
// src/proto_writer.zig:25-33
pub const ProtoWriter = struct {
    buf: std.ArrayList(u8),
    gpa: std.mem.Allocator,

    pub fn init(gpa: std.mem.Allocator) ProtoWriter {
        return .{ .buf = .empty, .gpa = gpa };
    }
```

`gpa` ("general-purpose allocator") is the convention name. The struct holds it so its methods can grow `buf` without the caller re-passing it on every append — but note `buf` itself is initialized to `.empty`, allocating *nothing* until the first write. That `.empty` is a 0.16-ism: `std.ArrayList` is now **unmanaged**, meaning it does not store its own allocator and you hand the allocator to *every* mutating call (`append(gpa, …)`, `deinit(gpa)`). The catalog flags this as the number-one place old tutorials misfire — see §A.14.

Where does the root allocator come from? `main` receives it. sismo pulls it out of `std.process.Init` and threads it down through the whole record pipeline (`cmd_record.zig:852`). When you allocate many small things and want to drop them all at once — parsing `/proc/pid/maps`, say — you wrap a scratch **arena** (`linux_proc_maps.zig:34-40`, `linux_bpf_capture.zig:384`): every `alloc` is a pointer bump, and one `deinit` frees the lot. For single objects there's `gpa.create`/`gpa.destroy` (`linux_bpf_capture.zig:441-442`); for raw byte buffers, `gpa.alloc`/`gpa.free` (`cmd_record.zig:474-497`).

And because the allocator is explicit, the test allocator can *count*: `std.testing.allocator` fails the test if a single byte leaks (`proto_writer.zig:104`). Leak detection falls out of the design for free.

> Full profiling context: [Chapter 9 — The shape of sismo](09-the-shape-of-sismo.md), where the allocator is threaded through `cmd_record.zig`.

---

## A.2 Optionals: null is in the type

Naïve design: a pointer that might be null, and a discipline of remembering to check it. Zig makes the maybe-ness part of the type. `?T` is "a `T`, or nothing." You cannot use the `T` until you've handled the nothing — the compiler won't let you.

The cleanest pattern is `orelse`, which supplies a value (or an early exit) when the optional is null:

```zig
// src/sismo.zig:69-72
const cmd = iter.next() orelse {
    std.debug.print("{s}", .{help_text});
    return;
};
```

`iter.next()` returns `?[]const u8` — there might be no next argument. `orelse { … return; }` says "if there is none, print help and bail." After that line `cmd` is a plain `[]const u8`, the null possibility *consumed by the type system*. Three shapes you'll meet constantly:

- `orelse default` / `orelse return` — supply a fallback (`linux_bpf_capture.zig:147`).
- `if (x) |v| { … }` — run a block *with* the unwrapped value bound to `v` (`linux_bpf_capture.zig:603`).
- `x.?` — assert non-null and unwrap; **panics if it's actually null** (`linux_bpf_capture.zig:1041`).

Optional struct fields default to `null` so a missing data source degrades instead of crashing (`cmd_record.zig:549`, `linux_bpf_capture.zig:372`). The gotcha is simple: `.?` is the loaded gun. Reach for `orelse` unless you can *prove* it's set.

> Full context: [Chapter 9](09-the-shape-of-sismo.md) reads the CLI dispatcher in `sismo.zig` line by line.

---

## A.3 Error handling: errors are values, not exceptions

There are no exceptions in Zig. An error is an ordinary value drawn from a named **error set**, and a function that can fail returns an **error union** `!T` — "a `T`, or one of these errors." You declare the set:

```zig
// src/unwinder.zig:47-54
pub const Error = error{
    InitFailed,
    NoModules,
    BadStack,
    Unwind,
};
```

A caller has exactly three things it can do with an `!T`, and each is a keyword:

- **`try`** — "if it's an error, return it up to *my* caller; otherwise give me the `T`." This is the workhorse; it propagates (`proto_writer.zig:58-61`).
- **`catch`** — handle it here. `catch |err| { log; fallback }` for recovery (`cmd_record.zig:462-465`); `catch null` / `catch return null` to convert an error into an optional or an early out (`linux_bpf_capture.zig:167`); `catch {}` to deliberately ignore (`linux_bpf_capture.zig:645`).
- **`switch`** on a returned error code to *map* it into your own set (`unwinder.zig:104-110`).

Because the error is in the return type, the compiler knows every function that can fail and forces you to confront it — `try`, `catch`, or a compile error. No silent swallow, no stack-unwinding you can't see. There is one sharp interaction with optionals — `errdefer` does **not** fire when a `?T` function returns `null` — covered in §A.7 and §A.14.

> Full context: [Chapter 9](09-the-shape-of-sismo.md) for `try`/`catch` in the pipeline; [Chapter 15](15-symbolization-rust-bridge.md) for error sets at the Rust FFI edge.

---

## A.4 Structs: data, methods, and sensible defaults

A Zig `struct` is a type that bundles fields and (optionally) methods. A method is just a function whose first parameter is `self`. Default field values let a struct be *partially* constructed — you write only what differs from the default. `ProtoWriter` (A.1) is a struct with methods; here's the default-field idiom that the proto encoders lean on hard:

```zig
// the "omit if zero" encoder pattern, perfetto_proto.zig:22-31
// a field left at its default (0 / null) is simply not written to the wire
```

The encoders in `perfetto_proto.zig:22-31` and `sismo_config.zig:109-112` are structs whose fields default to zero, and the encoder *skips any field still at its default* — so an unset proto field costs zero bytes. You construct with an anonymous literal `.{ .field = value }`, and any field you omit takes its default. The same trick gives you the **options-struct** idiom: a function takes one struct parameter with defaulted fields, so callers pass only the knobs they care about (`build.zig:117`, `heap_emit.zig:694-698`).

Structs double as **namespaces**: a `struct` with only `const` declarations and no fields is Zig's module/namespace unit (`sismo_config.zig:108/154/204`). A field can default to `undefined` when it's a scratch buffer the method fills before reading (`symbolizer.zig:51-59`, a 256-byte diagnostic buffer). And `self.* = undefined` deliberately *poisons* a freed handle so use-after-free trips the safety checks (`heap_ring_posix.zig:218`).

The layout gotcha — plain `struct` may reorder fields, `extern struct` guarantees C layout — is its own section (§A.9), because sismo's wire formats depend on it.

> Full context: [Chapter 12 — From sample to Perfetto packet](12-proto-encoding.md).

---

## A.5 Slices, arrays, strings, sentinels

A `[N]T` is a fixed-size array; its length is part of the type. A `[]T` is a **slice** — a fat pointer, `{ ptr, len }` — the universal "view into a run of `T`." And the Zig string is not a type at all: it's just `[]const u8`, a slice of bytes. String operations are plain functions over that slice:

```zig
// src/sismo.zig:74
if (std.mem.eql(u8, cmd, "--help") or std.mem.eql(u8, cmd, "-h")) { … }
```

`std.mem.eql` compares two slices byte for byte — there's no `==` for strings because there's no hidden machinery; equality is a function you call. You'll see `indexOf`, `trim`, `splitScalar`, `tokenizeScalar` the same way (`linux_bpf_capture.zig:146-166`), and slicing with `buf[a..b]` (`sismo_config.zig:91-97`).

C, though, wants **NUL-terminated** strings, and Zig models the sentinel *in the type*: `[:0]u8` is "a slice whose byte past the end is `0`," `[*:0]const u8` is "a many-item pointer terminated by `0`." sismo converts at the FFI boundary with `bufPrintZ` (`heap_ring_posix.zig:121-125`, `sismo_run.zig:58`) and passes `[*:0]const u8` params straight into C (`cmd_record.zig:94`, `linux_bpf_capture.zig:595`); `execve`-style argv is the gnarly `[*:null]const ?[*:0]const u8` (`cmd_record.zig:106-107`). A bare `[*]u8` many-item pointer (no length, no sentinel) is what you get from `mmap` (`heap_ring_posix.zig:93-98`).

The gotcha: `[*:0]const u8` is **not** `[]const u8`. They're different types; convert deliberately via `.ptr` or `buf[0..n :0]`.

> Full context: [Chapter 12](12-proto-encoding.md) builds the protobuf wire format out of byte slices.

---

## A.6 Enums and tagged unions

An `enum` is a named set of values; you can give it an integer backing for wire/ABI use (`enum(u64)`, `enum(u32)` — §A.9). A **tagged union** `union(enum)` is the workhorse: a value that is *exactly one of* several typed variants, carrying its discriminator with it. sismo uses one to say "what should the PMU sample on":

```zig
// src/focus_presets.zig:30-39
pub const Leader = union(enum) {
    cycles,
    role: pmu.Role,
};
```

A `Leader` is *either* `cycles` (a generic cycle counter, no payload) *or* `role: pmu.Role` (a model-specific event carrying a `Role` payload). You take it apart with an **exhaustive `switch`**, capturing the payload where one exists:

```zig
// the shape used at linux_bpf_capture.zig:1110-1119
switch (leader) {
    .cycles => …,
    .role => |r| …,   // |r| binds the payload
}
```

`|r|` binds the variant's payload; `|*r|` would bind a *pointer* so you can mutate it. The decisive feature: a `switch` over an enum/union must be **exhaustive** — add a variant and forget a case, and the program *won't compile*. That's not pedantry; it's how sismo guarantees every PMU source and every wire record type is handled (`build.zig:108-115`, `linux_bpf_capture.zig:96-107`). Enums also carry methods, `@tagName` for the variant's string, and `std.meta.stringToEnum` to parse one from text (`focus_presets.zig:20-60`).

> Full context: [Chapter 2 — the PMU](02-the-pmu.md) for the `Src`/`role` tagged union; [Chapter 11](11-bpf-loader-zig.md) for switching on it.

---

## A.7 `defer` and `errdefer`: cleanup that travels with the code

Naïve design: a `cleanup:` label at the bottom of the function and a discipline of `goto`-ing to it. Zig's `defer` puts the cleanup *next to the acquisition* and runs it at scope exit no matter how you leave:

```zig
// src/linux_bpf_capture.zig:142 (shape)
const fd = try open(...);
defer close(fd);          // runs when this scope ends, success or error
```

`errdefer` is the same, but fires **only on the error path** — perfect for "undo a half-built thing if the rest of construction fails." sismo uses it to free a freshly-created handle if a later step errors (`linux_bpf_capture.zig:441-442`, `heap_ring_posix.zig:133`, `sismo_config.zig:119`). Multiple `defer`s in a scope run in **reverse** order (last registered, first run) — they're a stack, which is exactly right for paired acquisitions.

Now the trap, and it's a real one. `errdefer` keys off the *error* path of an `!T`. It does **not** fire when a `?T` function returns `null` — because `null` is not an error. A function with many `return null` input-validation paths therefore needs a manual flag:

```zig
// src/cmd_record.zig:629-631
var ok = false;
defer if (!ok) args.deinit(gpa);
// … many `return null` paths here, none of which set ok …
// only the success path sets `ok = true` at the very end
```

The plain `defer` checks `ok` at scope exit and frees `workload_argv` on *any* early `return null`. Set `ok = true` only when you're committed to success. This is gotcha §A.14, item 4 — it bites precisely the people who learned `errdefer` first.

> Full context: [Chapter 11](11-bpf-loader-zig.md) (loader teardown) and [Chapter 9](09-the-shape-of-sismo.md) (CLI arg parsing).

---

## A.8 `comptime`: running Zig at compile time

The obvious question: how does one source tree compile for Linux *and* macOS without `#ifdef` soup? Answer: `comptime`. Zig runs ordinary Zig code at *compile* time, and `builtin.os.tag` and `builtin.cpu.arch` are comptime-known constants — so any branch on them is resolved by the compiler and the dead side is *deleted from the binary entirely*. No runtime check, no dead code.

The bluntest form is a compile-time assertion that the wrong target never even type-checks:

```zig
// src/linux_bpf_capture.zig:37-39
comptime {
    if (builtin.os.tag != .linux) @compileError("linux_bpf_capture is Linux-only");
}
```

Build this file for macOS and you get a *compile error*, not a runtime surprise. The same mechanism builds an entire counter table per architecture at compile time:

```zig
// src/linux_bpf_capture.zig:65-66
const COUNTERS: []const Counter = switch (builtin.cpu.arch) {
    .aarch64 => &[_]Counter{ … },   // ARM architectural PMU events
    else => &[_]Counter{ … },       // x86 fallback set
};
```

The `switch` runs at comptime; the binary contains only your target's table. You'll also meet `@compileError` guards paired with `comptime { }` `@sizeOf` assertions that catch ABI drift before runtime (`heap_wire.zig:86-107`), `comptime`-evaluated `if`s selecting capabilities (`cmd_record.zig:566`, `check.zig:36`), `inline for` to unroll over a tuple (`heap_emit.zig:277`), and the `struct {}` **stub idiom** that swaps a no-op module in on platforms a feature doesn't exist for (`cmd_record.zig:62-89`, `heap_protocol.zig:16-19`).

The subtle gotcha: `@compileError` only fires if its block is *analyzed*. Code behind a comptime-false branch is never analyzed, so its errors stay silent — which is why `check.zig` exists: it deliberately *forces* analysis of all-platform code so cross-target bugs surface (`check.zig:36`).

> Full context: [Chapter 13 — the cross-platform mirror](13-cross-platform.md) and [Chapter 16](16-the-build-system.md).

---

## A.9 `extern struct` and the wire ABI

A plain Zig `struct` makes no layout promise — the compiler may reorder fields for packing. That's fine for in-memory data, fatal for anything crossing a boundary: a BPF map, a Perfetto proto header, an `SCM_RIGHTS` control message, a shared-memory ring shared with another process. For those you need a **guaranteed C layout**, which is what `extern struct` (and `enum(intType)` for the discriminator) buys you:

```zig
// src/heap_wire.zig:18-22
pub const RecordType = enum(u64) {
    free = 0,
    malloc = 1,
    heap_name = 2,
};
```

The explicit `enum(u64)` and `= 0/1/2` pin the on-wire integer values — the consumer in another process (or another language) reads exactly these bytes. The records themselves are `extern struct align(8)` so their field order and padding are fixed (`heap_wire.zig:43-66`, `heap_ring_posix.zig:61-84`, `heap_protocol_posix.zig:54-64`).

And because Zig runs code at comptime (§A.8), you don't *trust* the layout — you *assert* it:

```zig
// src/heap_wire.zig:86-107 (shape)
comptime {
    if (@sizeOf(AllocRecord) != EXPECTED) @compileError("AllocRecord ABI drift");
}
```

Add a field, forget to update the padding, and the build breaks before a single mis-decoded byte ships. This is the "derived, not decreed" discipline applied to struct layout: the size is checked against the spec, not assumed.

> Full context: [Chapter 14 — Heap profiling](14-heap-profiling.md), where the ring's wire format is a compile-time-asserted cross-process ABI.

---

## A.10 C interop and the cast zoo

sismo is a four-language program; the Zig side talks to libbpf, to the Perfetto C++ SDK, to Rust, and to raw libc. Zig ingests a C header directly with `@cImport`/`@cInclude` — no binding generator, no FFI crate:

```zig
// src/linux_bpf_capture.zig:27-35 (shape)
const c = @cImport({
    @cInclude("bpf/libbpf.h");
    @cInclude("sismo_bpf.h");   // the wire-format shim header
});
```

Now `c.ring_buffer__new(...)` is a callable Zig function (`linux_bpf_capture.zig:588`), and C types appear as `c.struct_X`. When there's no header, declare the symbol with `extern "c"` (`symbolizer.zig:31-69`, `cmd_record.zig:94` for `setenv`, `:101-108` for `posix_spawnp`); for the common libc surface there's `std.c.*` (`heap_ring_posix.zig:117-137`).

Crossing the C boundary means casting, and Zig's casts are explicit builtins — the **cast zoo**:

| Builtin | Does | Anchor |
|---|---|---|
| `@ptrCast` + `@alignCast` | reinterpret an `*anyopaque` as a typed pointer | `linux_bpf_capture.zig:642` |
| `@intCast` | narrow/widen an int — **panics on overflow** in safe builds | `proto_writer.zig:49` |
| `@bitCast` | reinterpret same-width bits (e.g. `i32`↔`u32`) | `proto_writer.zig:79` |
| `@truncate` | drop high bits, no panic | `heap_ring_posix.zig:119` |
| `@intFromEnum` / `@intFromPtr` / `@ptrFromInt` | enum/pointer ↔ integer | `proto_writer.zig:85`, `linux_bpf_capture.zig:1053` |

C callbacks need the C calling convention, declared `callconv(.c)` (`unwinder.zig:32-36`, `linux_bpf_capture.zig:1065-1070`); the opaque user-data they carry is `?*anyopaque`, cast back to your type at the top of the callback (`linux_bpf_capture.zig:1040-1041`).

The casts each have a sharp edge: `@ptrCast` does **not** fix alignment — pair it with `@alignCast` or you get UB; `@bitCast` requires *equal* bit width; `@intCast` panics on overflow in safe builds (use `@truncate` if you mean to drop bits).

> Full context: [Chapter 11](11-bpf-loader-zig.md) for libbpf FFI and the cast zoo; [Chapter 15](15-symbolization-rust-bridge.md) for the Rust bridge.

---

## A.11 Concurrency and atomics

A thread is `std.Thread.spawn(.{}, fn, .{args})`, joined with `.join()`. The simple case is a worker that runs until a flag flips (`sample_target.zig:116-126`). The interesting case — the heart of sismo's Linux capture — is a dedicated worker draining the BPF ring buffer while the main thread coordinates via atomics:

```zig
// src/linux_bpf_capture.zig:591
self.worker = try std.Thread.spawn(.{}, workerEntry, .{self});
```

Cross-thread state is never a plain field; it's `std.atomic.Value(T)` (or the raw `@atomicLoad`/`@atomicStore`/`@atomicRmw` builtins) with an **explicit memory ordering** on every access. The worker's exit handshake uses `.store(.release)` / `.load(.acquire)` / `.swap(0, .acq_rel)` (`linux_bpf_capture.zig:1042-1043, 1073, 1088-1093`); the lock-free shared-memory heap ring uses raw atomics with `spinLoopHint` (`heap_ring_posix.zig:223-326`).

The orderings are *load-bearing*, and sismo documents why on the spot:

```zig
// src/heap_ring_posix.zig:283-289
/// Publish the size of the record `slice` was returned from. The
/// release-store synchronizes the payload bytes for the reader.
pub fn endWrite(self: *RingBuffer, slice: []u8) void {
    const size_field: *u32 = @ptrCast(@alignCast(slice.ptr - HEADER_BYTES));
    @atomicStore(u32, size_field, @intCast(slice.len), .release);
}
```

The `.release` store on the size field is the *only* thing that makes the payload bytes the writer just wrote visible to the reader: a reader that sees the size with an `.acquire` load is guaranteed to see the bytes too. Drop it to `.monotonic` and you have a data race that *works on x86 and corrupts on ARM*. The gotcha is two-part: (1) the ordering is not decoration — pick it deliberately (the rationale lives at `heap_ring_posix.zig:266-289`), and (2) always `join()` a thread before any state it touches goes out of scope.

> Full context: [Chapter 14](14-heap-profiling.md) for the release/acquire ring; [Chapter 11](11-bpf-loader-zig.md) for the worker-thread exit protocol.

---

## A.12 The standard library you'll actually meet

You don't need all of `std`; you need the dozen pieces sismo touches. The richest single example is the **interner** — a hash map that hands out small integer ids for repeated strings/stacks so the Perfetto trace stays small:

```zig
// src/linux_bpf_capture.zig:320-352 (shape)
const gop = try self.map.getOrPut(self.gpa, key);
if (!gop.found_existing) gop.value_ptr.* = self.next_iid;
return gop.value_ptr.*;
```

`getOrPut` is the canonical map move: one lookup that either finds the entry or makes a slot for it, telling you which via `found_existing`, and handing back a `value_ptr` to fill. Note the unmanaged signature — `getOrPut(self.gpa, key)` takes the allocator (§A.14). The surface you'll keep meeting:

- **`std.ArrayList`** (unmanaged): `.empty`, `.append(gpa, x)`, `.items`, `.clearRetainingCapacity()`, `.toOwnedSlice(gpa)`, `.deinit(gpa)`.
- **`AutoHashMapUnmanaged` / `StringHashMapUnmanaged`**: `getOrPut`, `found_existing`, `value_ptr`, iterators.
- **`std.mem`**: `eql`, `indexOf`, `trim`, `split*`/`tokenize*` (§A.5).
- **`std.fmt`**: `bufPrintZ`, `parseInt`, `comptimePrint`.
- **`std.posix`** / **`std.os.linux`**: `openat`, `read`, `sigaction`, `perf_event_open`, `prctl`, `execve`.
- **`std.heap`**: `ArenaAllocator`, `page_allocator`, `pageSize` (`check.zig:63`).
- **`std.fs` / `std.Io.Dir`**: 0.16 filesystem — see the next section, because this one *moved*.

> Full context: [Chapter 11](11-bpf-loader-zig.md) for the interner and hash maps; [Chapter 8](08-flamegraphs-and-perfetto.md) for what interning buys the trace.

---

## A.13 `build.zig` is a Zig program

The naïve mental model: a build file is config — a list of files and flags. Wrong. `build.zig` is **Zig code** that runs at build time and *constructs a dependency graph*; nothing executes until the build runner walks that graph. The entry point is an ordinary function:

```zig
// src/build.zig:276-337 (shape)
pub fn build(b: *std.Build) void {
    const exe = b.addExecutable(.{ … });
    b.installArtifact(exe);
    // … edges added with .step.dependOn(…) …
}
```

`b.addExecutable`, `b.createModule`, `b.installArtifact` (`build.zig:276-337`) create *nodes*; `standardTargetOptions`/`standardOptimizeOption` (`build.zig:53-54`) read the CLI; `.step.dependOn` (`build.zig:333, 421`) draws *edges*. The whole cross-platform fork happens on a comptime `switch (os_tag)` (§A.8). A generated artifact — the BPF object compiled by clang — enters the Zig world as a `LazyPath` turned into an import with `addAnonymousImport`, then `@embedFile`d into the binary (`build.zig:295-299`). And when the built-in steps aren't enough, you write your own: `CompileDbStep` is a custom step struct with a `makeFn` that runs your code during the walk (`build.zig:483-607`).

The gotcha: `b.path("…")` returns a **`LazyPath`**, not a string. It's a *promise* of a path resolved later in the graph walk — you can't `std.mem.eql` it against a string or print it as text. Treat build inputs as graph nodes, not values.

> Full context: [Chapter 16 — The build system as a Zig program](16-the-build-system.md).

---

## A.14 The Zig-0.16 gotcha sheet

sismo is on **Zig 0.16**, which moved several things. Most Zig material online predates it. Each row is a place where an older tutorial will hand you code that no longer compiles — or, worse, compiles and misbehaves — plus the chapter and `file:line` where it bites in sismo.

| # | 0.16 reality | What old tutorials say | Bites at | Chapter |
|---|---|---|---|---|
| 1 | **`std.ArrayList` is unmanaged.** Init with `.empty`; pass the allocator to *every* call: `append(gpa, x)`, `deinit(gpa)`, `toOwnedSlice(gpa)`. | `ArrayList(T).init(gpa)`, then `append(x)` with no allocator. | `proto_writer.zig:26-33`; `sismo_config.zig:30-37` | [9](09-the-shape-of-sismo.md), [12](12-proto-encoding.md) |
| 2 | **Hash maps are unmanaged too.** `getOrPut(gpa, key)`, `put(gpa, …)` take the allocator per call. | `StringHashMap(V).init(gpa)` then `put(k, v)`. | `linux_bpf_capture.zig:320-352` | [11](11-bpf-loader-zig.md) |
| 3 | **`main`/allocator come from `std.process.Init`.** Pull `init.gpa` and `init.minimal.args` from it. | `gpa = std.heap.GeneralPurposeAllocator(.{}){}` boilerplate in `main`. | `cmd_record.zig:852`; `sismo.zig:69` | [9](09-the-shape-of-sismo.md) |
| 4 | **`errdefer` does NOT fire on `?T` returning `null`** — only on `!T` errors. Use a `var ok = false; defer if (!ok) …`. | "`errdefer` always runs the cleanup on the failure path." | `cmd_record.zig:629-631` | [11](11-bpf-loader-zig.md) |
| 5 | **`extern struct` ≠ plain `struct` for layout.** Plain structs may reorder fields; only `extern`/`packed` give C layout. Guard with `comptime` `@sizeOf` asserts. | "Structs are laid out in declaration order." | `heap_wire.zig:43-66, 86-107` | [14](14-heap-profiling.md) |
| 6 | **`@ptrCast` does not fix alignment.** Pair it with `@alignCast` when going from `*anyopaque` to an aligned pointer, or you get UB. | "`@ptrCast` between pointer types just works." | `linux_bpf_capture.zig:642`; `heap_ring_posix.zig:164-166` | [11](11-bpf-loader-zig.md) |
| 7 | **`@intCast` panics on overflow in safe builds.** If you *mean* to drop high bits, use `@truncate`. | "`@intCast` truncates." | `proto_writer.zig:49`; `heap_ring_posix.zig:119` | [12](12-proto-encoding.md) |
| 8 | **`@bitCast` needs equal bit width.** `i32`↔`u32` is fine; mismatched widths are a compile error. | (often conflated with `@intCast`) | `proto_writer.zig:79` | [12](12-proto-encoding.md) |
| 9 | **Exhaustive `switch` is a feature.** A missing enum/union case is a *compile error*, not a fallthrough. Add a variant → the compiler lists every site to update. | "always add a `default:`." | `linux_bpf_capture.zig:96-107`; `build.zig:108-115` | [2](02-the-pmu.md), [16](16-the-build-system.md) |
| 10 | **`x.?` panics on null; `orelse` is safe.** Reach for `orelse`/`if (x) |v|` unless you can prove non-null. | "unwrap with `.?`." | `linux_bpf_capture.zig:1041` vs `:147` | [9](09-the-shape-of-sismo.md) |
| 11 | **`@compileError` only fires if its block is analyzed.** Code behind a comptime-false branch is invisible — `check.zig` exists to *force* whole-tree analysis. | "`@compileError` always triggers." | `check.zig:36`; `linux_bpf_capture.zig:37-39` | [13](13-cross-platform.md) |
| 12 | **`b.path(...)` returns a `LazyPath`, not a string.** It's a graph node resolved at walk time; don't compare or print it as text. | "build paths are strings." | `build.zig:295-299` | [16](16-the-build-system.md) |
| 13 | **0.16 filesystem is `std.Io.Dir`/`std.Io`.** `createFile(io, …)` takes an IO object, not the old `std.fs.cwd().createFile(…)`. | `std.fs.cwd().createFile(name, .{})`. | (filesystem call sites) | [9](09-the-shape-of-sismo.md) |
| 14 | **`[*:0]const u8` ≠ `[]const u8`.** A sentinel C string is a distinct type; convert via `.ptr` or `buf[0..n :0]`. | "a string is a string." | `cmd_record.zig:106-107`; `heap_ring_posix.zig:121-125` | [12](12-proto-encoding.md) |

> **The one rule of the gotcha sheet.** When a tutorial's snippet won't compile, the odds are it's a *managed-container* idiom (rows 1–2) or a *cast* it got away with on x86 (rows 6–8). Check those two first.

---

## A.15 What you now know

- **Allocators** are explicit values you thread through every allocating call — no GC, no global heap, and leak detection falls out for free (§A.1).
- **Optionals** (`?T`) and **error unions** (`!T`) put "maybe nothing" and "maybe failed" *in the type*, handled with `orelse`/`if |v|` and `try`/`catch` (§A.2–A.3).
- **Structs** carry methods, defaults, and double as namespaces; **enums** and **tagged unions** with **exhaustive `switch`** make illegal states uncompilable (§A.4, §A.6).
- **`defer`/`errdefer`** keep cleanup next to acquisition — but `errdefer` skips the `?T`-null path (§A.7).
- **`comptime`** runs Zig at build time, compiling away every per-OS and per-arch branch and asserting ABI sizes before runtime (§A.8–A.9).
- **C interop** is `@cImport`/`extern "c"` plus an explicit **cast zoo**, each cast with a sharp edge (§A.10).
- **Concurrency** is `spawn`/`join` with explicit, *load-bearing* atomic memory orderings (§A.11).
- **`build.zig`** is a Zig program that builds a dependency graph (§A.13), and **Zig 0.16** moved containers, the allocator entry point, and the filesystem — the gotcha sheet (§A.14) is the map of where the old tutorials lie.

You can now read sismo's Zig line by line. The fastest way to prove it: open [Chapter 11 — the Zig loader](11-bpf-loader-zig.md), the deep end, and watch every construct in this appendix show up in one 1,100-line file doing real work.

[« Chapter 20 — Reading a profile: the sismo UI](20-reading-the-sismo-ui.md)  ·  [Glossary »](glossary.md)
