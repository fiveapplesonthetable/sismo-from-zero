# Chapter 20 — Reading a profile: the sismo UI

*Prerequisite: [Chapter 8](08-flamegraphs-and-perfetto.md) (flame graphs and the trace model), and it helps to have read [Chapter 17](17-one-sample-end-to-end.md). A `.pftrace` is a pile of facts; this chapter is about turning it into an answer. We load the real tpd trace into **ui.sismo.dev**, tour every view, and let the UI tell us — in three clicks — that tpd's problem isn't the CPU at all.*

All UI citations are under `ui/src/plugins/dev.perfetto.Sismo/` in sismo's Perfetto overlay (`third_party/overlays/perfetto/...`); the deployed build screenshotted here is `v56.0-62ca1871c`. Every screenshot is the real tpd CPU trace from [Chapter 17](17-one-sample-end-to-end.md) (`Profiling pid 43526`, 68,034 samples), loaded and verified — nothing is mocked.

---

## 20.0 What the sismo UI *is*

In [Chapter 8](08-flamegraphs-and-perfetto.md) we said sismo emits a Perfetto trace so it can inherit Perfetto's UI for free. That's half true. The sismo UI is a **soft fork** of the Perfetto UI — the same trace-processor-in-WASM, the same timeline, the same SQL engine — with one large addition: a plugin, **`dev.perfetto.Sismo`**, that adds an *opinionated, question-first analysis layer* on top of the raw timeline.

The naïve design for a profiler UI is "show the user every track and let them figure it out." That is what the raw Perfetto timeline does, and it is *powerful* but *unguided* — you stare at a wall of tracks and have to already know what you're looking for. sismo's plugin registers its own landing page (`index.ts:40`, `route: '/sismo'`) that opens **instead** of the timeline, and frames the trace as a series of plain-English questions: *is this even a CPU problem? where did the cycles go? how were they scheduled?* The timeline is still there — one click away — but it is the *deep end*, not the front door.

> **The one rule for reading the sismo UI:** every screen is trying to answer a *question*, and the question is written at the top of the screen. Read the question first, the chart second. The plugin is structured exactly this way in code — `cpu/cpu_tabs.ts:54-57` literally lists the tabs as `'Summary'`, `'Where the cycles went'`, `'How were cycles spent'`, `'How cycles were scheduled'`.

The UI is organized into **domains** (CPU, Latency, Memory), each a lens on the same trace. We'll start where it starts: the CPU Overview.

---

## 20.1 The Overview — "is this even a CPU problem?"

Drop the trace onto **ui.sismo.dev** (or click *Open trace file*) and, once trace_processor finishes parsing, you land here:

![The sismo CPU Overview — Summary tab](images/ui-01-overview-summary.png)

Read it top-down. The header says **`ANALYSING · CPU · Overview`** and **`★ Profiling pid 43526`** — sismo recorded a single target process and its subtree (this is the `task_in_target_tree` subtree-following from [Chapter 18](18-the-linux-fix.md) paying off: the workers tpd forked are all here). Below it, four tabs: **Summary**, **Where the cycles went**, **How were cycles spent**, **How cycles were scheduled**.

The Summary tab asks the most important question a CPU profiler can ask, and it asks it *first*:

> **Is this even a CPU problem?**
> *Most of the time was spent off-CPU (81%) — much of this is likely a Latency question rather than a CPU one.*

This is the single most valuable thing the sismo UI does, and it is worth pausing on. A flame graph (which we are about to see) will *always* render — even if your program spent 99% of its life asleep, the flame graph of the 1% it ran looks just as confident and colorful. A beginner stares at it and starts optimizing the widest box, never realizing they're tuning the 1%. sismo refuses to let you make that mistake. The **THREAD-TIME SPLIT** bar spells it out:

- **18.7%** running on the CPU
- **1.0%** ready, not scheduled (wanted a core, didn't get one)
- **80.4%** waiting (blocked / sleeping)

For tpd this is exactly right and exactly what we'd expect from [Chapter 17](17-one-sample-end-to-end.md): tpd is a *pool daemon*. In `batch` mode it spends most of its wall-clock blocked — waiting on its `trace_processor` workers, on I/O, on the kernel. Only ~19% of its thread-time is actual on-CPU work. So before we look at a single stack, the UI has already told us the headline: **tpd is latency-bound, not CPU-bound.** (The three categories come straight from `thread_state` — `running` vs `runnable` vs the blocked/sleeping states — aggregated in `views/latency_view.ts:107-155`.)

The second panel, **"How much CPU did you use, and where did it go?"**, scopes down to that 18.7%:

- **CPU USED 53s**, **WALL WINDOW 51s**, **BUSIEST FUNCTION 33.3%**
- A **By function** table: `fun_76eb0` (**33.3%**, 18s), `rep_movs_alternative` (4.6%), `__memcpy_evex_unaligned_erms` (3.5%), `[unsymbolised]` (3.4%), `smp_call_function_many_cond` (3.3%), `mem_cgroup_commit_charge` (3.1%).

Read that table as a sentence. One symbol, `fun_76eb0`, is a third of all on-CPU time — that's a hot leaf worth a look. Below it the costs are *kernel* costs: `rep_movs_alternative` and `__memcpy_evex_unaligned_erms` are bulk memory copies; `mem_cgroup_commit_charge` and `smp_call_function_many_cond` are the kernel charging memory to a cgroup and shooting down TLBs. That is the signature of a process that **loads and parses a lot of data under a memory cgroup** — which is precisely what tpd's `trace_processor` workers do, parsing traces inside the per-trace memory budgets tpd sets. The UI handed us that diagnosis from the function table alone, before any flame graph. (The table is the `By function` aggregation in `cpu_data/overview.ts`; `[unsymbolised]` is sismo's honest label for frames `wholesym` couldn't resolve — see [Chapter 15](15-symbolization-rust-bridge.md).)

---

## 20.2 "Where the cycles went" — the flame graph

Click the second tab. Now we get the picture [Chapter 8](08-flamegraphs-and-perfetto.md) taught us to read:

![The sismo flame graph — Where the cycles went](images/ui-02-flamegraph.png)

This is a **flame graph** of the on-CPU samples (`cpu/flamegraph_tree.ts`). Recall the rules from Chapter 8: each box is a function; the **width is the fraction of samples** that had that function somewhere on the stack; the vertical axis is **call depth, not time**; identical sub-trees merge into one wide box. The controls top-right are the ones that matter:

- **Top Down / Bottom Up** — Top Down roots the graph at `main`/thread-entry and lets you drill *into* callees (good for "what is this thread *doing*"). Bottom Up inverts it, rooting at the leaves (good for "who *calls* this hot function `fun_76eb0`?").
- **Filters** (`SS: …` show-stack, `HF: …` hide-frame) — type a pattern to keep or drop stacks. This is how you isolate one worker or one library.
- **Display** — toggles like merging recursive frames.

The flame graph and the Summary's function table are the same data from two angles: the table is the *leaves* ranked, the flame graph is the *paths*. You use the table to find a hot symbol and the flame graph to find *how the program got there*. For tpd, switching to **Bottom Up** and clicking `fun_76eb0` answers "is this one call site or many?" in one move.

The honest caveat from [Chapter 7](07-stacks-and-symbols.md) shows up here too: because this is a VM without a kernel built for frame pointers everywhere, some towers bottom out in `[unsymbolised]` — the UI draws them rather than hiding them, so you can see *how much* is unresolved instead of being quietly misled.

---

## 20.3 "How cycles were scheduled" — activity over time

The third question is about *time*, which a flame graph deliberately throws away. Click the fourth tab:

![How cycles were scheduled — activity over time](images/ui-03-scheduled-activity.png)

Two sub-views, **Over time** and **By core** (`cpu/scheduled_tab.ts`). The *Over time* lane slices the trace into equal columns and shows, per column, how busy the process was and how much concurrency it had — the on-screen text says it plainly: *"Each column is an equal slice of the trace. The lanes share one time axis, so you can line churn up against concurrency and load. Click a column — or drag across several — to see who was busy in that window, then jump to the timeline framed on it."*

This is the bridge between the aggregate (the flame graph, which has no time) and the timeline (all time, no aggregation). It is how you answer "*was the work steady, or was it a spike at T=12s?*" — a question the flame graph literally cannot express. **By core** answers the parallel question: did the work pile onto one core while the others sat idle (a scalability bug), or did it spread? (In the screenshot the activity chart is mid-compute — the hourglass — which is itself a useful thing to know the UI does on a 35 MB trace.)

---

## 20.4 The domain selector — CPU, Latency, Memory

So far every screen has been a *CPU* lens. The header control labelled **`CPU · Overview ▾`** (title `"Switch analysis domain"`, `domain_shell.ts:122`) switches lenses entirely:

![The analysis-domain dropdown](images/ui-05-domain-menu.png)

The menu (`page_common.ts`, `DOMAIN_NODES`) offers:

- **CPU** → Overview (where we've been) and **Focus lenses ›** — the PEBS-precise event lenses from [Chapter 4](04-skid-and-pebs.md). On this trace they're inert: the VM has no PEBS, so there is no cache-miss-attributed data to show (the UI greys out what a recording "can't yet produce", per the comment in `focus_presets.zig` and the focus pages). That greyed-out lens is itself a teaching moment — *this is what "no PEBS" looks like to a user.*
- **Latency** — the off-CPU lens (next section).
- **Memory** — marked **not available**. Memory is a parked domain in this build (`views/memory_view.ts:27`, *"Memory (coming soon)"*) because Linux heap capture isn't wired yet ([Chapter 14](14-heap-profiling.md)). The UI shows the domain but tells you the truth about it.

The domain selector is the whole philosophy in one widget: the UI *knows* there's more than one question you could ask of a trace, and it makes the question explicit instead of burying it in a track you have to find.

---

## 20.5 The Latency domain — "was your time on CPU, or off it?"

Remember the Summary's verdict: 80% of tpd's time was *off* CPU. The Latency domain is where you chase that 80%:

![The Latency domain — off-CPU analysis](images/ui-06-latency.png)

The top question, **"Was your time on CPU, or off it?"**, restates the thread-time split (18.7% on-CPU) and then breaks the *off*-CPU time into *why*: waiting for a core (runnable but not scheduled), blocked / I/O, sleeping (`views/latency_view.ts:130-155`). For a CPU profiler this is the part beginners never reach on their own — the flame graph can't see it, because off-CPU time has no on-CPU stack to sample. sismo reconstructs it from the **`thread_state`** table, which exists only because sismo also recorded scheduling via ftrace/`traced_probes` ([Chapter 6](06-ftrace-and-scheduling.md)). On-CPU sampling and off-CPU scheduling are two different data sources ([Chapter 10](10-bpf-programs.md) and [Chapter 13](13-cross-platform.md)); the Latency domain is where their union pays off.

The bottom panel, **"What was running while you were runnable"**, is the killer feature for a *server*: when tpd wanted a core but didn't get one, *who took it?* It lists the processes and threads that were on-CPU during tpd's runnable-but-waiting windows — i.e., your contention. For tpd those rows are its own `trace_processor` workers (the subtree), which is the expected, healthy answer: tpd waits on the workers it spawned. If instead you saw an *unrelated* process there, you'd have found a noisy neighbour.

---

## 20.6 The raw timeline — the deep end

Everything above is the *guided* layer. One click on **`Open timeline`** (top-right, `index.ts:72`) drops you into the unmodified Perfetto timeline:

![The raw Perfetto timeline with tpd's threads and the call-tree panel](images/ui-04-timeline.png)

This is the view a Perfetto veteran expects, and it is worth knowing your way around it:

- **Top:** the overview **minimap** of the whole 50-second trace; drag to zoom, the grey shows the visible window.
- **`Threads (by process)`**, then two summary tracks sismo adds: **"Your CPU usage (% of total capacity)"** and **"System concurrency (cores in use)"** — the same numbers as the Overview, drawn as timeline counters so you can line them up against everything else.
- **`[upid 1] (pid 43526)`** expands to tpd's threads: `tpd_server (tid 43542)`, `…(tid 43540)`, and so on, each with a **`tpd_server — stacks`** track. Every tick mark on a stacks track is **one `perf_sample`** — a single CPU sample from [Chapter 10](10-bpf-programs.md), placed at the instant it fired. You are looking at the raw output of `on_tick` spread across wall-clock time.
- **Bottom:** select any region (or a whole track) and the **`Profile (full trace)` / `Profile (call tree)`** panel builds a flame graph / call tree of *just that selection* — `Sample count`, `Top Down` / `Bottom Up`, the same filters. This is how you go from "something is hot at T=22s" (timeline) to "and *this* is the stack" (profile) without leaving the page.

The timeline is the ground truth — every aggregate in the guided views is a SQL query over the same `perf_sample` and `sched_slice` rows you can see here. Which is the perfect segue to the last view.

---

## 20.7 Query (SQL) — the trace is a database

The left sidebar's **Query (SQL)** page (and the omnibox — type `:` and a query, as the search bar advertises) drops you to raw **PerfettoSQL** over the trace ([Chapter 8](08-flamegraphs-and-perfetto.md)). Every guided panel above is sugar over a query you can write yourself. The By-function table, for instance, is essentially:

```sql
-- samples attributed to each thread, the query behind the timeline tracks
select t.name as thread, count(*) as samples
from perf_sample p join thread t using(utid)
group by 1 order by 2 desc;
```

against the **`perf_sample`** table — the same query we ran from the command line in [Chapter 18](18-the-linux-fix.md) to prove the subtree fix worked (it returned `tpd_server` ≈ 42.9k and `trace_processor` ≈ 25.1k). When a guided view doesn't answer your exact question, the SQL page always can: it is the floor underneath the whole UI, and it is why "emit a Perfetto trace" was the right call in [Chapter 8](08-flamegraphs-and-perfetto.md) — you inherited an entire query engine.

---

## 20.8 The case study, in one paragraph

Put the tour back together as the story of *one real investigation*. We opened tpd's profile and the **Overview** told us in one sentence it was **80% off-CPU** — a latency problem, not a CPU one (§20.1). We glanced at **Where the cycles went** and saw the on-CPU minority was `fun_76eb0` plus kernel memory-cgroup and copy costs — the fingerprint of `trace_processor` parsing under tpd's memory budgets (§20.2). We confirmed the work was spread over the whole run, not a spike, in **How cycles were scheduled** (§20.3). We switched to the **Latency** domain and saw the off-CPU time was tpd waiting on its *own* workers — healthy contention, not a noisy neighbour (§20.5). And when we wanted the raw truth, the **timeline** showed every `perf_sample` on every `tpd_server` thread, with a call-tree on demand (§20.6), all of it queryable as **SQL** (§20.7). At no point did we have to *guess* which question to ask — the UI asked them for us, in order, and answered each from the trace.

That is the whole point of the guided layer: a flame graph tells you where the cycles went; the sismo UI tells you *whether you should even be looking at cycles.*

---

## 20.last What you now know

- The sismo UI is a **soft fork of the Perfetto UI** plus the **`dev.perfetto.Sismo`** plugin, which adds a **question-first** guided layer that opens *instead of* the timeline (`index.ts:40`).
- The **CPU Overview** leads with **"is this even a CPU problem?"** — a **thread-time split** (on-CPU / runnable / blocked) that stops you optimizing a program that's actually asleep. For tpd: **18.7% on-CPU, 80.4% waiting.**
- The four CPU tabs are four questions: **Summary** (verdict + hot functions), **Where the cycles went** (flame graph), **How were cycles spent** (efficiency), **How cycles were scheduled** (activity over time / by core).
- The **domain selector** switches lenses — **CPU**, **Latency** (off-CPU: who took the core while you waited), **Memory** (parked). **Focus lenses** are inert without **PEBS**.
- The **timeline** is the deep end: per-thread **stacks** tracks where every tick is one **`perf_sample`**, plus an on-demand call-tree; the **SQL** page is the floor under everything.
- Every guided panel is a query over **`perf_sample`** and **`sched_slice`** — the tables sismo's whole pipeline (Chapters 9–16) exists to fill.

You can now read a sismo profile the way a professional does: question first, chart second, SQL when you need the truth. The next chapter takes the controls away from the demo trace and has you **capture your own**.

[« Chapter 19 — Capture a profile yourself](19-capture-it-yourself.md)  ·  [Appendix A — Zig from zero »](A-zig-from-zero.md)
