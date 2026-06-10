# Chapter 16 — The build system as a Zig program

*Prerequisite: [Chapter 9 — The shape of sismo](09-the-shape-of-sismo.md). You've seen the single binary and the data flow through it; now you'll see how that binary is assembled — and the surprise is that the build script is not a config file but a Zig program that constructs a dependency graph, wiring four languages (Zig, C++, Rust, BPF C) and an entire embedded Perfetto into one executable.*

All file citations are under `/home/zim/dev/sismo-test/sismo`, the sismo fork; cite paths like `build.zig:142`.

---

## 16.1 The obvious question: what runs when you type `zig build`?

Imagine the naïve mental model: `zig build` reads `build.zig` the way `make` reads a `Makefile` — top to bottom, each line a command, executed in order. That model breaks the moment you open the file, because `build.zig` opens with `const std = @import("std")` and defines `pub fn build(b: *std.Build) void`. It is *Zig source code*. The Zig compiler compiles it into a tiny program — the **build runner** — and then *runs* it.

But here's the part that trips everyone: running `build()` does not build anything. It *describes* a build. Every call like `b.addExecutable(...)` or `b.addSystemCommand(...)` allocates a node and hangs it off a graph rooted at `b`. The nodes have edges (`step.dependOn(&other.step)`). Only after `build()` returns — once the whole graph exists — does the runner *walk* it, topologically, running each step's `make` function in dependency order, in parallel where the graph allows.

> **The one rule of this chapter.** `build.zig` is a Zig program that builds a *graph*; nothing runs until the graph is walked. Every `addSystemCommand`, `addExecutable`, `addObject`, and `dependOn` is graph *construction*, not execution. Read `build()` as "what nodes exist and how are they wired," never as "what happens first."

That single shift — config-as-data versus build-as-code — is why sismo can do things a `Makefile` cannot express cleanly: branch the entire pipeline on the target OS at *graph-construction* time (Zig's `switch`), share one `c_sources` table between the real build and a `compile_commands.json` generator, and define a brand-new build step as a struct with a `makeFn`. We'll meet all three.

The entry point is short enough to read whole:

```zig
// build.zig:52
pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});
    const os_tag = target.result.os.tag;
```

`standardTargetOptions` (`build.zig:53`) wires the `-Dtarget=` flag into a resolved target; `standardOptimizeOption` (`build.zig:54`) wires `-Doptimize=`. Both return *values* you thread through the rest of the graph — `target` decides which libc and which CPU, `optimize` decides Debug versus ReleaseFast. Neither does any work. They register options and hand you the resolved result.

---

## 16.2 One table, two consumers: the `c_sources` manifest

The obvious question for any multi-language build is: where is the list of C/C++ files, and how do you keep it from drifting out of sync with the tooling that also needs to know about them (clangd, clang-tidy)? sismo's answer is a single typed table at the top of the file:

```zig
// build.zig:26
const c_sources = [_]CSource{
    .{ .path = "src/c/sample_target_sdk.c", .language = .c, .component = .sample_target },
    .{ .path = "src/c/sismo_traced.cc", .language = .cpp, .component = .sismo_unix },
    .{ .path = "src/c/sismo_consumer.cc", .language = .cpp, .component = .sismo_unix },
    .{ .path = "src/c/sismo_trace_query.cc", .language = .cpp, .component = .sismo_unix },
    .{ .path = "src/c/perfetto_ds.cc", .language = .cpp, .component = .sismo_unix },
    .{ .path = "src/c/sismo_traced_probes.cc", .language = .cpp, .component = .sismo_linux },
};
```

Each entry is a comptime struct literal carrying a `Component` enum — `sample_target`, `sismo_unix`, or `sismo_linux` (`build.zig:12`) — and a `Language` enum (`build.zig:18`). The component tag is the routing key: it says *which binary* this source belongs to and *on which OS*. The Zig compiler (the C++ glue from Chapter 12, `perfetto_ds.cc` and `sismo_consumer.cc`) is tagged `sismo_unix`; the embedded `traced_probes` producer from Chapter 13 is tagged `sismo_linux` because it only compiles on Linux.

Two different parts of the build iterate this one table. The real build calls `addComponentSources`:

```zig
// build.zig:357
fn addComponentSources(b, mod, component, is_macos) void {
    for (c_sources) |src| {
        if (src.component != component) continue;
        mod.addCSourceFile(.{
            .file = b.path(src.path),
            .flags = flagsFor(src.language, is_macos),
            .language = if (src.language == .c) .c else .cpp,
        });
    }
}
```

It filters the table by component and adds each matching source to a module with the right flags. The *other* consumer is the `compile-db` step (§16.7), which walks the *same* table to emit `compile_commands.json`. Because both read one array, they cannot disagree about which files exist — the comment at `build.zig:6` makes the contract explicit: "To add a new C/C++ source: append an entry here." That is build-as-code paying off: the source-of-truth is a value, and any number of graph nodes can read it.

### The flags are also derived, not decreed

`flagsFor` (`build.zig:45`) is a two-axis switch — language × OS — returning one of four flag arrays. Look at what every one of them shares:

```zig
// build.zig:40
const c_flags_macos: []const []const u8 = &.{ "-std=c11", "-fno-omit-frame-pointer" };
const c_flags_linux: []const []const u8 = &.{ "-std=c11", "-D_GNU_SOURCE", "-fno-omit-frame-pointer" };
```

`-fno-omit-frame-pointer` appears in *all four* arrays — it is not optional. Recall from [Chapter 7 — Stacks and symbols](07-stacks-and-symbols.md) that sismo's kernel-side BPF unwinder walks the stack by chasing **frame pointers** (`UNWIND_FRAME_POINTER`). If any C or C++ frame in the call chain dropped its frame pointer, the walk would lose the thread there. The comment at `build.zig:37` spells it out. The Linux array additionally carries `-D_GNU_SOURCE`, because Perfetto's public headers call `syscall(__NR_gettid)` and need the GNU glibc surface. The flag set is *computed* from the build axes, not pasted per file.

---

## 16.3 The per-OS switch: the whole pipeline forks at comptime

Here is the pivot of the entire build, and the clearest illustration of build-as-code. A `Makefile` would smear OS conditionals across dozens of rules. sismo branches *once*, on a single `switch`, and the unreachable arms never even get analyzed:

```zig
// build.zig:142
switch (os_tag) {
    .macos, .linux => addUnixPipeline(b, target, optimize, cargo, cargo_target_subdir),
    .windows => addWindowsPipeline(b, target, optimize),
    else => {},
}
```

`os_tag` came from the resolved target (`build.zig:55`), so it is known the instant `build()` runs. macOS and Linux share the Unix pipeline; Windows gets a stripped pipeline that builds only `sample-target` (its POSIX bits — the flock session lock, `posix_spawnp` — need Windows analogs first, per the comment at `build.zig:135`); any other OS produces an empty build. This is the same `builtin.os.tag` dispatch you saw threaded through the *runtime* code in [Chapter 13 — Scheduling and the cross-platform mirror](13-cross-platform.md), except here it selects *which subgraph gets constructed*.

`addUnixPipeline` (`build.zig:149`) then derives a per-target name for the Perfetto output directory so a macOS host can hold both a native `out/sismo` and a cross-compiled `out/sismo_linux_x64` side by side (`build.zig:165-180`). That name is *derived* from `(arch, os)`, and — critically — `build.zig` and `tools/setup-perfetto` must agree on it (`build.zig:164`), because one constructs the path and the other populates it.

---

## 16.4 The four-language link surface

sismo is a polyglot, and the build is where the four languages get fused into one ELF (or Mach-O). The obvious question is: what actually gets linked, and in what order does the graph produce each input? Here is the module map for the `sismo` binary on Linux.

```
                       ┌──────────────────────────────────────────┐
   build.zig (Zig)     │  sismo_mod  (root_source_file=sismo.zig)  │
   constructs ───────► │  link_libc = link_libcpp = true          │
                       └───────────────┬──────────────────────────┘
            ┌──────────────────────────┼───────────────────────────────┐
            ▼                          ▼                                ▼
   ┌─────────────────┐      ┌──────────────────────┐        ┌────────────────────┐
   │ C++ SDK glue    │      │ Rust static lib       │        │ BPF object (C)     │
   │ addCSourceFile  │      │ addLibraryPath +       │        │ clang -target bpf  │
   │ perfetto_ds.cc  │      │ linkSystemLibrary      │        │  → sched.bpf.o     │
   │ sismo_*.cc      │      │  ("rust_bridge")       │        │ addAnonymousImport │
   │ (Component tag) │      │ ← cargo build (Run)    │        │  → @embedFile      │
   └────────┬────────┘      └──────────┬───────────┘         └─────────┬──────────┘
            │                          │                               │
            ▼                          ▼                               ▼
   ┌─────────────────┐      ┌──────────────────────┐        ┌────────────────────┐
   │ libsismo_       │      │ framehop (unwind)    │        │ embedded into the   │
   │  libperfetto.a  │      │ wholesym (symbolize) │        │ Zig binary as bytes;│
   │ ← ninja (Run)   │      │ disasm               │        │ handed to libbpf at │
   │ addObjectFile   │      │ = librust_bridge.a   │        │ runtime (Ch 10-11)  │
   └─────────────────┘      └──────────────────────┘        └────────────────────┘
```

Walk the four inputs in build order.

**Zig** is the root. `b.createModule` (`build.zig:276`) builds `sismo_mod` from `src/sismo.zig` with `link_libc` and `link_libcpp` both true — the C++ standard library is needed because the Perfetto archive is C++. This module *is* the binary; everything else attaches to it.

**C++ glue** comes from the `c_sources` table via `addComponentSources(b, sismo_mod, .sismo_unix, is_macos)` (`build.zig:283`), plus the `sismo_linux` component when `is_linux` (`build.zig:289`). These are the thin SDK shims from Chapter 12.

**Rust** is linked as a static library, but it's produced by an *external command*:

```zig
// build.zig:117
const cargo = b.addSystemCommand(&.{
    "cargo", "build",
    "--manifest-path", b.pathFromRoot("rust-bridge/Cargo.toml"),
    "--profile", cargo_profile,
});
```

`addSystemCommand` (`build.zig:117`) adds a `Run` node — a node whose `make` shells out to `cargo`. The profile is *derived* from the optimize mode: `Debug → "dev"`, anything Release → `"release"` (`build.zig:108`). The Zig module then points its library search path at cargo's output dir (`build.zig:317`) and links the result by name:

```zig
// build.zig:317
sismo_mod.addLibraryPath(b.path(b.fmt("rust-bridge/target/{s}", .{cargo_target_subdir})));
sismo_mod.linkSystemLibrary("rust_bridge", .{});
```

That gives sismo framehop (the unwinder of [Chapter 15 — Symbolization and the Rust bridge](15-symbolization-rust-bridge.md)) and wholesym. But the *ordering* matters: a static library on the link line must exist before the link runs. So at `build.zig:333` the binary's step is told `sismo_exe.step.dependOn(&cargo.step)` — an explicit graph edge forcing `cargo build` to complete before the final link. The Rust archive does not appear by magic; it appears because there is an edge in the graph that puts it there first.

**BPF C** is the fourth language, and the most interesting — covered next.

---

## 16.5 The generated BPF object: `clang` → `@embedFile`

Recall from [Chapter 10 — The BPF programs](10-bpf-programs.md) and [Chapter 11 — The Zig loader](11-bpf-loader-zig.md) that sismo's kernel-side sampler is C compiled to BPF bytecode, and the Zig loader hands those bytes to libbpf at runtime. The obvious question: how do the compiled BPF bytes get *into* the binary? You could ship a `.o` file alongside the executable and load it from disk — but then you'd have a second file to install, find, and keep in lockstep with the binary. sismo's answer is to embed the object *inside* the executable at build time. That requires two graph nodes wired together:

```zig
// build.zig:294
const bpf_inc = b.fmt("-I{s}", .{b.path("src/c/sismo_bpf").getPath(b)});
const bpf_compile = b.addSystemCommand(&.{ "clang", "-target", "bpf", "-D__TARGET_ARCH_x86", bpf_inc, "-Wno-missing-declarations", "-O2", "-g", "-c" });
bpf_compile.addFileArg(b.path("src/c/sismo_bpf/sched.bpf.c"));
bpf_compile.addArg("-o");
const bpf_o = bpf_compile.addOutputFileArg("sched.bpf.o");
sismo_mod.addAnonymousImport("sched.bpf.o", .{ .root_source_file = bpf_o });
```

Read this as graph plumbing, not as commands. `addSystemCommand` (`build.zig:295`) makes a `Run` node that invokes `clang -target bpf`. `addFileArg` (`build.zig:296`) feeds it the input source as a tracked dependency. The load-bearing call is `addOutputFileArg` (`build.zig:298`): it returns a **LazyPath** — a path that *does not exist yet* and will only be filled in when this node's `make` actually runs. (This is the gotcha from the Zig catalog: `b.path` and friends return lazy paths, not strings.)

That lazy path is then handed to `addAnonymousImport("sched.bpf.o", ...)` (`build.zig:299`), which makes the compiled object importable from Zig under the name `"sched.bpf.o"`. Cross over to the loader and you see the other end of the wire:

```zig
// src/linux_bpf_capture.zig:297
const bpf_obj_bytes = @embedFile("sched.bpf.o");
```

`@embedFile` slurps the file's bytes into a `[]const u8` *constant baked into the binary* at compile time. So the chain is: `clang` compiles `sched.bpf.c` to `sched.bpf.o` (a `Run` node) → `addAnonymousImport` exposes it under a name → `@embedFile` (a different `Run`/compile of `sismo.zig`) reads it. The dependency is implicit but real: the Zig compile cannot finish until the lazy path is resolved, which cannot happen until `clang` has run. The graph orders them for you. At runtime, `linux_bpf_capture.zig` hands `bpf_obj_bytes` to `bpf_object__open_mem` — *no file on disk*. The kernel program ships *inside* the userspace one.

Finally, libbpf itself is a system library (`build.zig:300`): `sismo_mod.linkSystemLibrary("bpf", .{})`. The object is *embedded*; the loader library is *linked*.

---

## 16.6 Perfetto: an external ninja build folded into the graph

sismo does not vendor a hand-trimmed copy of Perfetto. It builds the real thing — service (`traced`), `trace_processor_shell`, and a static archive of the C++ SDK — from a pinned upstream checkout, using Perfetto's own GN/ninja system, and folds *that* build into the Zig graph as one more `Run` node.

```zig
// build.zig:201
const perfetto_build = b.addSystemCommand(&.{b.pathFromRoot("tools/build-perfetto")});
if (sismo_target) |trip| perfetto_build.setEnvironmentVariable("SISMO_TARGET", trip);
```

`tools/build-perfetto` (a thin wrapper over `python/tools/build_perfetto.py`) runs `ninja` over the targets sismo needs — the GN list is `["sismo:sismo_libperfetto", "traced"]`, plus `trace_processor_shell` on native builds (`python/tools/build_perfetto.py:91-97`). The product is `libsismo_libperfetto.a`, a comprehensive static archive built from sismo's *own* GN target `//sismo:sismo_libperfetto`, defined in `infra/perfetto-build/sismo/BUILD.gn` and symlinked into the Perfetto checkout as `//sismo` by `setup-perfetto` (`build.zig:184-186`).

The archive is linked by `linkPerfetto` (`build.zig:395`), which adds the include path, the archive itself, and the OS-specific runtime libraries, then — the crucial edge again — depends on the build step:

```zig
// build.zig:408
mod.addObjectFile(lib_a);
switch (os_tag) {
    .macos => { mod.linkFramework("CoreFoundation", .{}); mod.linkSystemLibrary("dl", .{}); },
    .linux => { mod.linkSystemLibrary("dl", .{}); mod.linkSystemLibrary("pthread", .{}); mod.linkSystemLibrary("rt", .{}); },
    else => {},
}
step.dependOn(build_step);
```

`addObjectFile` (`build.zig:408`) puts the `.a` on the link line; the per-OS `switch` adds `dl`/`pthread`/`rt` on Linux, `CoreFoundation` + `dl` on macOS via `linkFramework`/`linkSystemLibrary`; and `step.dependOn(build_step)` (`build.zig:421`) forces the ninja build to complete first. `lib_a` is itself a LazyPath — `perfetto_out.path(b, "libsismo_libperfetto.a")` (`build.zig:210`) — into the per-target out dir from §16.3, which is exactly why the out-dir name had to match between `build.zig` and the setup script.

### Why the host compiler is `zig cc`

Perfetto normally builds with a vendored hermetic clang. sismo flips that off. The GN args at `setup_perfetto.py:97-98` set `is_system_compiler = true` and `is_hermetic_clang = false`, and point `cc`/`cxx`/`ar` at `zig cc` / `zig c++` / `zig ar` (`setup_perfetto.py:105-107`). The reason is libc++ collision: Perfetto's `use_custom_libcxx` bundles its *own* libc++ into the archive, and those symbols then fight zig's libc++ at the final link. Flipping hermetic clang off leaves exactly one libc++ — zig's — in the link (the comment at `setup_perfetto.py:86-91` walks through this). Using `zig cc` as a clang drop-in is also what makes *cross-compilation* possible: zig ships libc, libc++, and lld for every target, so a macOS host can produce a Linux archive with no Linux toolchain installed (`setup_perfetto.py:21-24`).

> **Note: the protobuf-shadow gotcha.** Because Perfetto is built with `is_system_compiler = true`, the host's include path is in play — and on a machine with `libprotobuf-dev` installed, the system `/usr/include/google/protobuf` *shadows* Perfetto's bundled `buildtools/protobuf`. The ninja build then fails compiling protobuf with errors like `no member 'SimpleDtoa'` and `incomplete type TcParseFunction`: an old system header gets picked up, and its include guard blocks the bundled one. The fix is to move the system protobuf aside for the duration of the build (`sudo mv /usr/include/google/protobuf /usr/include/google/protobuf.sismo-bak`, build, then restore). Do *not* `apt remove libprotobuf-dev` — other system packages depend on it. This is a host-environment shadowing problem, not a sismo or toolchain bug. (You'll meet it again, hands-on, in [Chapter 19 — Capture a profile yourself](19-capture-it-yourself.md).)

### The toolchain bootstrap

Before any of this runs, `python/tools/install_build_deps.py` pins the world: **Zig 0.16.0** (`install_build_deps.py:69`), **Rust 1.94.0** (`install_build_deps.py:70`), and a Perfetto git SHA (`PERFETTO_PIN`, e.g. `a85b5352…` at `install_build_deps.py:105`). It fetches checksummed tarballs for Zig and Rust (idempotent via `.stamp` files), shallow-clones Perfetto detached at the pin, then applies sismo's bridge **patches** (`third_party/patches/perfetto/*.patch`, applied as a `git am` series so the patch state *is* `git log PERFETTO_PIN..HEAD`) and copies **overlays** (sismo-permanent additions like the UI embedder). Patches are for in-flight upstream PRs and get deleted when they merge; overlays are permanent files that don't map to any PR (`install_build_deps.py:23-39`). The build is reproducible because every input is pinned by version or SHA-and-checksum.

---

## 16.7 A custom build step: `compile-db` as a struct with a `makeFn`

The last build-as-code lesson is that *you* can define a build step. A step is not a magic keyword; it is a `std.Build.Step` with a function pointer. sismo's `compile-db` step generates `compile_commands.json` for clangd from the *same* `c_sources` table (§16.2), so the IDE's view can never drift from the build's view.

```zig
// build.zig:483
const CompileDbStep = struct {
    step: std.Build.Step,

    fn create(b: *std.Build) *CompileDbStep {
        const self = b.allocator.create(CompileDbStep) catch @panic("OOM");
        self.* = .{ .step = std.Build.Step.init(.{
            .id = .custom, .name = "compile-db", .owner = b, .makeFn = make,
        }) };
        return self;
    }
```

A step is a struct embedding `std.Build.Step` as its first field (`build.zig:484`). `Step.init` takes a `makeFn` (`build.zig:493`) — the function the runner calls when it walks this node. Inside `make` (`build.zig:499`), the code walks `c_sources`, assembles include paths and flags with `flagsFor` (reusing the §16.2 logic), serializes a JSON array by hand, and writes it out:

```zig
// build.zig:554
try std.Io.Dir.cwd().writeFile(io, .{
    .sub_path = out_path,
    .data = buf.items,
});
```

Note the Zig 0.16 surface: `std.Io.Dir.cwd().writeFile(io, ...)` takes an explicit `io` from `b.graph.io` (`build.zig:553`) and unmanaged `std.ArrayList` buffers initialized with `.empty` and appended with the allocator passed per-call (`build.zig:538-545`) — the new I/O and container conventions from the Zig catalog, applied right here in the build script. The step is then registered as a named target:

```zig
// build.zig:65
const compile_db = CompileDbStep.create(b);
const step = b.step("compile-db", "Generate compile_commands.json at the repo root");
step.dependOn(&compile_db.step);
```

`b.step` (`build.zig:66`) creates the user-visible `zig build compile-db`; `dependOn` (`build.zig:67`) hangs the custom node under it. Now `zig build compile-db` walks to `CompileDbStep.make` and runs your code. That's the whole mechanism — a struct, a function pointer, an edge.

### The sibling sentinel: `zig build check`

One more named step earns its place: `check` (`build.zig:82-101`) compiles `src/check.zig` — a module that `@import`s every OS-portable module — for an *arbitrary* target, without dragging in Perfetto or rust-bridge. It exists so a macOS developer can catch a Linux-only compile regression with `zig build check -Dtarget=x86_64-linux` and no Linux machine. Recall from [Chapter 13](13-cross-platform.md) that Zig's `@compileError` guards only fire if the offending code is *analyzed*; `check.zig` exists to *force* that analysis across platforms. It is the build graph enlisted as a cross-compilation conscience.

---

## 16.8 What you now know

- **`build.zig` is a Zig program**, not config: `pub fn build(b: *std.Build)` constructs a dependency **graph**; nothing executes until the runner *walks* it. Every `addExecutable`/`addSystemCommand`/`dependOn` is graph construction.
- The **`c_sources` table** is one typed array (`Component` × `Language`) read by *both* the real build (`addComponentSources`) and the `compile-db` generator, so they cannot drift. `-fno-omit-frame-pointer` is mandatory in every flag set for frame-pointer unwinding.
- The whole pipeline forks on `switch (os_tag)` at comptime — `addUnixPipeline` vs `addWindowsPipeline` — and unreachable arms are never analyzed.
- Four languages fuse into one binary: **Zig** root module, **C++** SDK glue from the table, **Rust** linked as `librust_bridge.a` (produced by an `addSystemCommand` cargo `Run` node, ordered by an explicit `dependOn` edge), and **BPF C** compiled by `clang -target bpf` to a **LazyPath** object, exposed via `addAnonymousImport` and pulled in with `@embedFile` — the kernel program ships *inside* the userspace binary.
- **Perfetto** is built from a pinned upstream checkout by an external ninja `Run` node into `libsismo_libperfetto.a`, linked via `addObjectFile`; `setup-perfetto` builds it with `zig cc` (`is_hermetic_clang = false`) to avoid libc++ collisions and enable cross-compile. Watch for the **protobuf-shadow** gotcha from system `libprotobuf-dev`.
- The toolchain is pinned by `install_build_deps.py`: **Zig 0.16.0**, **Rust 1.94.0**, a Perfetto `PERFETTO_PIN` SHA, with bridge **patches** and permanent **overlays** layered onto the checkout.
- A **custom build step** is just a struct embedding `std.Build.Step` with a `makeFn` (`CompileDbStep`); `zig build check` is the cross-platform compile sentinel that forces `@compileError` analysis on every target.

You can now read sismo's build the way you read its runtime: a graph of nodes, edges, and derived constants. The graph assembles the binary — but to believe the binary *works*, you need to watch one real sample travel the whole pipeline, with real numbers.

[« Chapter 15 — Symbolization and the Rust bridge](15-symbolization-rust-bridge.md)  ·  [Chapter 17 — One sample, end to end »](17-one-sample-end-to-end.md)
