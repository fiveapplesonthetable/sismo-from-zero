# Chapter 15 — Symbolization and the Rust bridge

*Prerequisite: [Chapter 7 — Stacks and symbols](07-stacks-and-symbols.md) and [Chapter 11 — The Linux CPU profiler II: the Zig loader](11-bpf-loader-zig.md). Recall that sismo never writes a function name into a sample while recording — it writes a `(mapping, rel_pc)` pair and moves on. This chapter delivers the step that turns those numbers into names: the offline symbolization pass, the **foreign function interface** (FFI) to the Rust libraries that do the heavy lifting, and the honest answer to "why is this profiler written in four languages?"*

The citations refer to the sismo source tree at `/home/zim/dev/sismo-test/sismo` (the `fiveapplesonthetable/sismo` fork). Paths look like `src/perf_symbolize.zig:142`. Line numbers are against the tree at time of writing; the named function or symbol is the reliable anchor — search if a number has drifted.

---

## 15.1 Why symbolize *after* recording, not during

The obvious question: if sismo knows the sampled address at capture time, why not look up the function name right there and write `"mem_cgroup_commit_charge"` into the trace? Three things break.

First, **cost in the hot path.** Recall from [Chapter 11](11-bpf-loader-zig.md) that a CPU sample arrives on a worker thread draining a ring buffer, dozens of times per second per core. Symbol lookup means parsing ELF, walking DWARF, demangling — milliseconds of work that would perturb the very thing you're measuring. A profiler that disturbs the program is a profiler that lies, and [Chapter 1](01-what-a-profiler-is.md) was emphatic that the whole game is making the lie cheap.

Second, **the symbols might not be present yet.** A stripped binary on disk has no function names; the matching debug info may live in a separate `-dbgsym` package, or on a remote `debuginfod` server that has to be fetched over the network. You do not want a network round-trip inside your sampling loop.

Third — and this is the design key — **trace_processor already does this for `perf` traces, and sismo wants to inherit that.** Perfetto's own `traced_perf` writes raw `(mapping, rel_pc)` frames and leaves symbolization to an offline step that appends `ModuleSymbols` packets which the SQL engine matches back to frames by `(build_id, address)`. sismo emits the same wire shape ([Chapter 12](12-proto-encoding.md)), so it can reuse Perfetto's symbolization protocol verbatim. The header comment states the contract:

```zig
// src/perf_symbolize.zig:5
//! traced_perf writes raw stack frames as (mapping, rel_pc) pairs with no
//! function names — perfetto leaves symbolization to an offline step. This
//! module is that step for sismo: it pulls the unsymbolized frames out of
//! the recorded trace via the trace_processor C++ library (src/c/
//! sismo_trace_query.cc), resolves each with wholesym (src/symbolizer.zig),
//! and appends `ModuleSymbols` packets that trace_processor matches back to
//! the frames by (build_id, address).
```

So the pass runs once, at the end of `sismo record`, after the trace file is closed and `StopBlocking` has returned. It reopens the finished `.pftrace`, asks it which frames are still nameless, resolves them, and appends the answers to the same file. The recording is already complete and correct when this starts — which is why the whole pass is *best-effort*: a symbolization failure prints a note and loses nothing.

```zig
// src/perf_symbolize.zig:136
pub fn symbolizeTrace(gpa: std.mem.Allocator, io: std.Io, trace_path: []const u8) void {
    symbolizeTraceImpl(gpa, io, trace_path) catch |err| {
        std.debug.print("sismo record: symbolization skipped ({s})\n", .{@errorName(err)});
    };
}
```

The public entry point returns `void`, not `!void` — it cannot fail from the caller's perspective. The fallible work lives in `symbolizeTraceImpl`, and the one `catch` at the boundary converts any error into a printed line. That is the **error-union swallow at the edge** pattern: do the risky work in a `!void` function, catch once where it stops mattering.

> Note: "offline" here means *after the recording*, not *on another machine*. The pass still runs inside the same `sismo` process, milliseconds after the last sample. It is offline only in the sense that it is out of the sampling loop.

## 15.2 Asking the trace which frames are nameless

Imagine the naïve design: sismo kept a list, while recording, of every `rel_pc` it emitted, and replays that list now. That list would duplicate state the trace file *already holds*, it would be wrong the moment any frame got symbolized by another mechanism, and it would not survive across the two languages — the frames are written by C++ SDK glue ([Chapter 12](12-proto-encoding.md)), not by the Zig that would own the list.

The better answer: ask the trace. `trace_processor` is a SQL engine over the trace's tables ([Chapter 8 — Flame graphs and the Perfetto trace](08-flamegraphs-and-perfetto.md)), and "which frames have no symbol" is a query. sismo links the trace_processor C++ library and runs exactly the query trace_processor's *own* symbolizer runs:

```cpp
// src/c/sismo_trace_query.cc:22
constexpr char kQueryUnsymbolized[] =
    R"(
      select spm.name, spm.build_id, spf.rel_pc, spm.load_bias
      from __intrinsic_stack_profile_frame spf
      join __intrinsic_stack_profile_mapping spm on spf.mapping = spm.id
      where (spm.build_id != '' or spm.name GLOB '[[]kernel.kallsyms]*')
        and spf.symbol_set_id IS NULL
      order by spm.name, spm.build_id, spm.load_bias
    )";
```

Read it off. `stack_profile_frame` is one row per distinct sampled address; `stack_profile_mapping` is one row per loaded module (the `(module, rel_pc)` decomposition from [Chapter 7](07-stacks-and-symbols.md)). `symbol_set_id IS NULL` is the predicate "this frame has no name yet." The `build_id != ''` filter drops anonymous mappings the symbolizer can't possibly resolve — which is why `linux_proc_maps.zig` goes to such trouble to attach a build-id to every mapping, synthesizing one when the ELF lacks a `NT_GNU_BUILD_ID` note (`linux_proc_maps.zig:216`, `synthBuildId`). And the `ORDER BY` is load-bearing: it makes rows arrive *grouped by module*, so the Zig consumer can build one module at a time without a hash map of modules.

The C++ side is deliberately thin — it runs the query and calls a function pointer per row:

```cpp
// src/c/sismo_trace_query.cc:73
cb(ctx, name_str, /*name_len*/..., build_id_str, /*build_id_len*/...,
   static_cast<uint64_t>(rel_pc.AsLong()),
   static_cast<uint64_t>(load_bias.AsLong()));
```

That callback is a Zig function. This is the first of three FFI shapes in this chapter — **C++ calls into Zig, once per row** — and it is the same trampoline idea you met in [Chapter 11](11-bpf-loader-zig.md): a `callconv(.c)` function with a `?*anyopaque` context.

```zig
// src/perf_symbolize.zig:83
fn onRow(
    ctx: ?*anyopaque,
    name_ptr: [*]const u8, name_len: usize,
    build_id_ptr: [*]const u8, build_id_len: usize,
    rel_pc: u64, load_bias: u64,
) callconv(.c) void {
    const self: *Collector = @ptrCast(@alignCast(ctx.?));
    ...
}
```

`callconv(.c)` makes this function use the C calling convention, so a C++ function pointer can call it. The `?*anyopaque` is an untyped, nullable pointer — C's `void*` — and the first two lines recover the real type: `ctx.?` asserts it is non-null (we passed it ourselves, so it is), then `@ptrCast(@alignCast(...))` reinterprets the bytes as a `*Collector`. The `@alignCast` is not optional ornamentation: `@ptrCast` changes the type but does *not* fix alignment, and `anyopaque` has alignment 1, so without the `@alignCast` the cast to a pointer with stricter alignment is a compile error. The two casts together are the standard "untyped C pointer back to my struct" idiom; you will see it five times in this chapter alone.

### Grouping rows into modules without a map

Because rows arrive sorted, `onRow` → `collect` keeps only a pointer to the *current* (trailing) module and extends it while the key matches:

```zig
// src/perf_symbolize.zig:115
const same = cur != null and
    cur.?.load_bias == load_bias and
    std.mem.eql(u8, cur.?.name, name) and
    std.mem.eql(u8, cur.?.build_id_hex, build_id);

const m = if (same) cur.? else blk: {
    try self.modules.append(gpa, .{ .name = try gpa.dupe(u8, name), ... });
    break :blk &self.modules.items[self.modules.items.len - 1];
};
```

When the `(name, build_id, load_bias)` key changes, a new `Module` is appended and becomes the new trailing one. Duplicate `rel_pc` values — many samples hitting the same instruction, which is the *common* case in a hot function — are collapsed through a `seen` set (`perf_symbolize.zig:129`) so each address is resolved once. Note `gpa.dupe(u8, name)`: the `name` slice points into C++-owned memory that is valid only for the duration of the callback, so the Zig side copies it. Crossing an FFI boundary means owning your own copy of anything you keep.

## 15.3 The Rust bridge: three handles, one calling convention

The obvious question: why is the actual symbol lookup not in Zig too? Because the hard parts — unwinding from frame pointers and DWARF, parsing every debug-info format, talking to `debuginfod`, demangling Rust and C++ — already exist as excellent, battle-tested Rust crates from the `samply` profiler. Rewriting `framehop` (the unwinder) and `wholesym` (the symbolizer) in Zig would be thousands of lines of duplicated, less-tested work. sismo borrows them instead.

The three crates are compiled into a single static library, `librust_bridge.a`, by an ordinary `cargo build` driven from the build system ([Chapter 16 — The build system as a Zig program](16-the-build-system.md)):

```zig
// build.zig:117
const cargo = b.addSystemCommand(&.{
    "cargo", "build", "--manifest-path",
    b.pathFromRoot("rust-bridge/Cargo.toml"), "--profile", cargo_profile,
});
```

```zig
// build.zig:317
sismo_mod.addLibraryPath(b.path(b.fmt("rust-bridge/target/{s}", .{cargo_target_subdir})));
sismo_mod.linkSystemLibrary("rust_bridge", .{});
```

The Rust crate declares `crate-type = ["staticlib"]` and pulls in `framehop`, `wholesym`, `object`, and a pair of pure-Rust disassemblers (`rust-bridge/Cargo.toml`). It exposes a hand-written C ABI — three opaque handle types, free functions named `sismo_<subsystem>_<verb>`. The header `rust-bridge/include/bridge.h` is the canonical contract, but Zig does *not* `@cImport` it. Instead, each Zig wrapper re-declares the signatures inline. That is a deliberate choice, stated in the unwinder's doc comment:

```zig
// src/unwinder.zig:7
//! Zig does not `@cImport` the bridge header today; the C header
//! (`rust-bridge/include/bridge.h`) is the canonical reference, this
//! module is the canonical Zig API.
```

Why re-declare rather than import? `@cImport` ingests *C* declarations and gives you `c_int`, `[*c]u8` C-pointer types, and `extern struct`s named `c.struct_foo` — fine for a real C header you don't control, but here the surface is twelve functions you wrote yourself. Re-declaring by hand lets each wrapper present a *Zig-native* API (slices instead of pointer+length, error unions instead of return codes, bundled register structs) over the raw C entry points. The header and the Zig decls must agree byte-for-byte; the comment says so, and a mismatch is a link-time or — worse — a silent-ABI bug. This is the second FFI shape: **Zig calls into Rust, by name.**

### The shape of an `extern "c"` declaration

A function with no Zig body, declared `extern "c"`, is a promise that the linker will find a symbol with this name and C signature:

```zig
// src/unwinder.zig:58
extern "c" fn sismo_unwinder_create_arm64() ?*Unwinder;
extern "c" fn sismo_unwinder_destroy(u: ?*Unwinder) void;
extern "c" fn sismo_unwinder_add_module(
    u: *Unwinder, base_avma: u64,
    mach_o_data: [*]const u8, mach_o_len: usize,
) c_int;
```

`Unwinder` is an **opaque type** — `pub const Unwinder = opaque {};` (`unwinder.zig:26`) — a type with no known size or fields. You can hold a `*Unwinder`, pass it, store it, but never dereference it; the storage lives on the Rust side inside a `Box<Unwinder>`. This is exactly how you model "a handle the other language owns": the pointer is real, the bytes behind it are none of Zig's business. Notice too the `extern` signatures speak in C terms — `[*]const u8` (a many-item pointer) plus a separate `usize` length, because C has no slices. The Zig *public* API will hide that.

## 15.4 Wrapping a C return code in a Zig error set

The naïve FFI wrapper just exposes `sismo_unwinder_add_module` and lets every caller remember that `-1` means bad mach-o and `-2` means no unwind info. That is how you get bugs: a caller checks `rc != 0`, treats `-2` as fatal, and refuses to profile a module that merely lacked `__eh_frame`. The Zig idiom is to convert the integer protocol into a typed **error set** at the wrapper boundary, so the *type system* carries the meaning.

```zig
// src/unwinder.zig:47
pub const Error = error{
    OutOfMemory,   // create returned null
    InvalidMachO,  // add_module rc=-1: not a 64-bit mach-o
    NoUnwindInfo,  // add_module rc=-2: parsed, but no unwind sections
};
```

```zig
// src/unwinder.zig:102
pub fn addModule(u: *Unwinder, base_avma: u64, image: []const u8) Error!void {
    const rc = sismo_unwinder_add_module(u, base_avma, image.ptr, image.len);
    return switch (rc) {
        0 => {},
        -1 => error.InvalidMachO,
        -2 => error.NoUnwindInfo,
        else => error.InvalidMachO,
    };
}
```

Three transformations happen in eight lines. The C `[*]const u8 + usize` pair becomes a single Zig **slice** `image: []const u8`, and `image.ptr`/`image.len` re-split it at the boundary — callers never hand-carry a length. The integer return code becomes `Error!void`, an **error union**: either the empty value `{}` on success or a typed error. And the `switch` is *exhaustive over the protocol* — `0`, `-1`, `-2`, and a catch-all `else` that aliases anything unexpected to `InvalidMachO` rather than risking an unhandled value. A caller now writes `try unwinder.addModule(...)` and the compiler forces them to handle — or propagate — the failure, with names instead of magic numbers.

`create` does the same for the null-handle convention, using `orelse` to turn "Rust returned null" into an error:

```zig
// src/unwinder.zig:92
pub fn create() Error!*Unwinder {
    return sismo_unwinder_create_arm64() orelse error.OutOfMemory;
}
```

`sismo_unwinder_create_arm64()` returns `?*Unwinder` (nullable). `orelse error.OutOfMemory` reads as "the value, or if it's null, this error" — collapsing the nullable into the error union. The whole lifecycle is then RAII-clean in Zig with `defer`:

```zig
// src/macos_cpu_samples_capture.zig:258
const u = unwinder.create() catch |err| { ...; return; };
defer unwinder.destroy(u);
```

`defer unwinder.destroy(u)` queues the cleanup to run at scope exit no matter how the function leaves — the third pillar of FFI hygiene, after "own your copies" and "name your errors": **pair every create with a deferred destroy on the next line**, so the handle cannot leak.

> **The one rule of this bridge.** A handle the other language owns is opaque, and its lifetime is yours to bracket. Create returns a `?*Opaque`; the wrapper turns null into an error; the very next line is `defer destroy(...)`. Anything you receive across the boundary as a pointer+length, you copy if you keep it. Get those two reflexes right and three-language memory management stops being scary.

## 15.5 Calling *back* into the target: the read-stack callback

The unwinder has a problem the symbolizer doesn't: to walk a stack, it must *read* the target process's memory — follow a frame pointer to the next frame, over and over. But `framehop` is a library; it has no idea how to read another process's address space (that is `mach_vm_read_overwrite` on macOS, a stack-snapshot buffer for the heap profiler). So the bridge inverts control: *you* tell it how to read 8 bytes, by passing a function pointer.

This is the third and richest FFI shape: **Zig hands Rust a Zig function that Rust calls during the call.** The callback type, declared in Zig to match the C `typedef`:

```zig
// src/unwinder.zig:32
pub const ReadStackCb = *const fn (
    addr: u64,
    out_value: *u64,
    user_data: ?*anyopaque,
) callconv(.c) c_int;
```

Read it: "given an address, write the 8 bytes there to `*out_value`, return 0 on success or non-zero on an unmapped page." The `?*anyopaque user_data` is how you smuggle state into a C-ABI callback — Zig closures capture an environment, but an environment can't cross the C ABI, so the *one* allowed piece of per-call state is this untyped pointer you route through. The unwinder's doc comment spells out exactly that constraint (`unwinder.zig:18`).

The macOS CPU sampler is the live caller. Its callback reads from the sampled task's address space:

```zig
// src/macos_cpu_samples_capture.zig:63
fn readStackCb(addr: u64, out: *u64, user_data: ?*anyopaque) callconv(.c) c_int {
    const ctx: *const ReadCtx = @ptrCast(@alignCast(user_data.?));
    const got = sampler.vmReadInto(ctx.task, addr, std.mem.asBytes(out)) catch return 1;
    if (got < @sizeOf(u64)) return 1;
    return 0;
}
```

There it is again — `@ptrCast(@alignCast(user_data.?))` recovers the `*ReadCtx`, which carries the Mach `task` port to read through. A short-read or an error becomes the non-zero return, which tells `framehop` to stop walking. And the walk itself bundles the four registers into a struct so the call site can't transpose them:

```zig
// src/macos_cpu_samples_capture.zig:374
const n = unwinder.walk(u, .{
    .pc = reg.cleanPC(), .fp = reg.cleanFP(),
    .lr = reg.cleanLR(), .sp = reg.cleanSP(),
}, readStackCb, ctx, &pcs);
```

The wrapper's `Regs` struct exists *because* "four positional `u64`s is too easy to flip" — its doc comment says so verbatim (`unwinder.zig:39`). `walk` unpacks the struct back into positional arguments for the C call (`unwinder.zig:124`) and returns the count of program counters written into `pcs`. The data flow is a loop that briefly reverses direction: Zig calls Rust's `walk`, Rust calls Zig's `readStackCb` several times to chase the frame chain, then Rust returns the resolved stack to Zig. (On Linux the BPF program captures the user stack in-kernel via frame pointers — [Chapter 10](10-bpf-programs.md) — so this live `walk` is the macOS path; the snapshot variant `walkSnapshot` at `unwinder.zig:141` serves the heap profiler of [Chapter 14](14-heap-profiling.md), unwinding a copied stack buffer with no callback at all.)

## 15.6 Resolving an address to a name (and a file, and a line)

The symbolizer mirrors the unwinder's shape exactly — opaque handle, error-union API, slice parameters — because consistency across the two wrappers is itself a feature. Its lifecycle: `create`, `addModule` per image, `resolve` per address, `destroy`. The interesting wrinkle is in how results come back. C can't return three variable-length things, so `resolve` takes caller-owned buffers and *out-params* for the lengths:

```zig
// src/symbolizer.zig:139
pub fn resolve(s: *Symbolizer, avma: u64, name: []u8, file: []u8) Resolved {
    if (name.len == 0) return .{};
    var file_len: usize = 0;
    var line: u32 = 0;
    const n = sismo_symbolizer_resolve(s, avma, name.ptr, name.len,
        file.ptr, file.len, &file_len, &line);
    return .{ .name_len = n, .file_len = file_len, .line = line };
}
```

The caller stack-allocates `var name_buf: [1024]u8` and `var file_buf: [1024]u8` (`perf_symbolize.zig:573`), passes them as slices, and gets back a small `Resolved` struct of *lengths* — then slices the buffers to those lengths to read the bytes. A `name_len` of 0 means "no symbol matched." The `file_len` and `line` are populated only when the module carried DWARF debug info; a symtab-only module names the function but can't point at a source line. This is the same buffer-and-length dance C programmers know as `snprintf`, lifted into a tidy Zig return struct.

`addModule` carries a richer story, because *why a module failed to symbolize* is the most useful thing sismo can tell a user staring at hex in the UI. The wrapper accepts an optional `Diag` sink:

```zig
// src/symbolizer.zig:51
pub const Diag = struct {
    symbol_count: u64 = 0,
    err_buf: [256]u8 = undefined,
    err_len: usize = 0,
    pub fn err(self: *const Diag) []const u8 { return self.err_buf[0..self.err_len]; }
};
```

On success `symbol_count` tells you how many symbols loaded; on failure `err` is a slice of wholesym's reason string. `addModule` returns `error.SymbolLoadFailed` (rc `1`) distinct from `error.BadArgument` (`symbolizer.zig:128`) — a loaded-but-empty module is a *different* problem from a malformed request, and the trace shouldn't conflate them. Note one subtlety the comment flags (`symbolizer.zig:24`): a failed load still registers the AVMA *range*, so resolves inside it return 0 cleanly instead of falling through to an adjacent module's symbols. Taking the range either way is what keeps modules from bleeding into each other.

### The address convention that makes the round-trip work

The single most error-prone thing in symbolization is which address space you're in. A frame is sampled as an absolute virtual address; the trace stores it as `rel_pc` (module-relative); wholesym wants yet another flavor. sismo pins the convention with a comment and one line of arithmetic:

```zig
// src/perf_symbolize.zig:549
// base_avma = load_bias makes the bridge's `rel = avma - base_avma`
// equal `rel_pc - load_bias`, the module-relative address wholesym wants.
```

By registering each module at `base_avma = load_bias`, the bridge's internal `avma - base_avma` reduces to `rel_pc - load_bias` — precisely wholesym's relative-lookup input. So sismo can pass the trace's `rel_pc` straight to `resolve` and the answer lands. The convention is closed on the *other* end too: the SQL query selected `spf.rel_pc`, and the emitted `AddressSymbols.address` must equal that same `rel_pc` for trace_processor to match the name back ([Chapter 12](12-proto-encoding.md)). One number, the same on both sides of the file — derived, not decreed.

## 15.7 Writing the answers back, and telling the user the truth

For each module, `buildModuleSymbols` (`perf_symbolize.zig:542`) resolves every `rel_pc`, builds a `ModuleSymbols` protobuf message by hand with `ProtoWriter` ([Chapter 12](12-proto-encoding.md)), and the top-level loop wraps each in a `TracePacket` and appends it to the trace file:

```zig
// src/perf_symbolize.zig:205
if (out.bytes().len > 0) {
    var file = try std.Io.Dir.cwd().openFile(io, trace_path, .{ .mode = .read_write });
    defer file.close(io);
    const end = try file.length(io);
    try file.writePositionalAll(io, out.bytes(), end);
}
```

A Perfetto trace is a *concatenation* of length-delimited `TracePacket`s, so appending more bytes at the end is a legal trace that simply carries the symbol records after the samples — no rewrite, no parse-and-re-emit. `writePositionalAll` at offset `end` is the whole mechanism. The function name itself gets one cleanup first: wholesym returns `"matmul +12"` (name plus offset), but trace_processor recomputes the per-frame offset itself, so `stripOffset` (`perf_symbolize.zig:623`) trims the trailing ` +<digits>` before emitting just `"matmul"`.

Then the pass does something most profilers don't: it *diagnoses*. `report` and `printGuidance` (`perf_symbolize.zig:424`, `:452`) classify every module into `ok` / `partial` / `unresolved` / `no_symbols` and, when something didn't resolve, print concrete next steps:

```zig
// src/perf_symbolize.zig:476
std.debug.print("\n  {s}\n    {d} symbols loaded, but 0/{d} sampled addresses "
    ++ "fell inside any function.\n", .{ s.name, s.symbol_count, s.n_addrs });
std.debug.print("    this is NOT a missing-symbols problem. "
    ++ "The sampled addresses don't match this build.\n", .{});
```

The distinction is the point. **`no_symbols`** means wholesym couldn't load debug info at all — actionable by installing a `-dbgsym` package or setting `DEBUGINFOD_URLS`, and the guidance reads `/etc/os-release` to print the *right* command for your distro (`installHint`, `:509`). **`unresolved`** means symbols *loaded* but no sampled address fell in any function — a build-id mismatch, where the binary changed since recording; the fix is `readelf -n`, not a package install. A profiler that hands you hex and shrugs has failed at the last step; sismo treats "I couldn't name this" as information worth reporting precisely.

The disassembly path alongside this (`collectModuleDisasm`, `:296`, feeding the third Rust crate via `disasm.zig`) follows the identical FFI shape — `extern "c" fn sismo_disasm_module`, a `callconv(.c)` per-instruction callback, a `?*anyopaque` context — and the source/asm sidecar it produces is explicitly flagged in the source as a temporary hack (`perf_symbolize.zig:234`, "delete with the real sidecar"). It is worth knowing it exists; it is not worth treating as settled architecture.

## 15.8 Why four languages

Step back and count. A single CPU sample's name passes through, in order: a **BPF** program written in restricted C that captured the stack ([Chapter 10](10-bpf-programs.md)); **Zig** that drained it, interned it, and encoded the trace ([Chapters 11](11-bpf-loader-zig.md)–[12](12-proto-encoding.md)); **C++** SDK glue that emitted the packets and, here, ran the SQL query; and **Rust** that unwound and symbolized. Four languages is not an accident or a mess — it is each layer using the tool that owns its domain:

| Language | Role in sismo | Why it, and not Zig |
|---|---|---|
| **C (BPF)** | the in-kernel sampler (`sched.bpf.c`) | the kernel's eBPF toolchain speaks restricted C; there is no choice |
| **Zig** | orchestration, all proto encoding, FFI glue | the language sismo is *written in*; owns memory, threads, the wire format |
| **C++** | Perfetto SDK + trace_processor (`src/c/*.cc`) | Perfetto is a large C++ codebase; sismo links it rather than reimplements it |
| **Rust** | framehop, wholesym, disasm (`librust_bridge.a`) | samply's unwinding/symbolization crates are best-in-class; borrow, don't rewrite |

Zig is the *spine* — it calls C++ and Rust, and is called back by both. The bridges are narrow and boring on purpose: a dozen `sismo_*` C functions, opaque handles, error-coded returns wrapped into Zig error sets. The cost of three FFI boundaries is the cost of not rewriting framehop, wholesym, trace_processor, and a BPF runtime — a bargain sismo takes deliberately. The architecture map names exactly this division: "Zig owns all proto + orchestration; C++ is thin SDK glue; Rust is the borrowed libraries; BPF is the only kernel-side C."

## 15.9 What you now know

- **Symbolization is offline by design**: recording writes `(mapping, rel_pc)` pairs cheaply; the names are filled in after the trace closes, mirroring Perfetto's own `ModuleSymbols` protocol so sismo inherits trace_processor's SQL and UI.
- **The trace tells you which frames are nameless** — `kQueryUnsymbolized` over `stack_profile_frame`/`stack_profile_mapping` with `symbol_set_id IS NULL`, returned row-by-row through a `callconv(.c)` callback into Zig.
- **The Rust bridge** packages framehop, wholesym, and a disassembler into one `librust_bridge.a` static library with a hand-written C ABI, linked via `cargo build` + `linkSystemLibrary`.
- **Clean FFI in Zig** is three reflexes: model the other language's storage as an **opaque type**; turn C return codes and null handles into a typed **error set** at the wrapper boundary (`switch(rc)`, `orelse error.X`); bracket every handle with `defer destroy`. Recover a `?*anyopaque` context with `@ptrCast(@alignCast(...))`, and copy anything you keep across the boundary.
- **Control can flow back**: the **read-stack callback** lets Rust's unwinder read the target's memory through a Zig function you supply, with state smuggled through the `user_data` pointer.
- **The address convention** `base_avma = load_bias` makes one `rel_pc` valid on both sides of the file, so resolved names match their frames.
- **sismo diagnoses failures**: `no_symbols` (install debug info) is a different problem from `unresolved` (build-id mismatch), and the pass prints the right fix for each.
- **Four languages, by design**: C for BPF, Zig for the spine and the wire format, C++ for borrowed Perfetto, Rust for borrowed unwinding/symbolization.

Every line we've cited — the loaders, the encoders, the bridges — has to be *compiled and linked* into one binary across four toolchains: a Zig program, a `cargo` invocation, a Perfetto ninja build, and a `clang` pass that targets BPF. How that graph is wired, and why nothing runs until it's walked, is the next chapter.

[« Chapter 14 — Heap profiling](14-heap-profiling.md)  ·  [Chapter 16 — The build system as a Zig program »](16-the-build-system.md)
