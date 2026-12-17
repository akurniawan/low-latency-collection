# The GB10 bench

This folder is not a project. It is a component that each project uses.
It grows one part at a time, when a project needs the part.

## What it does

- It measures a function and reports the spread: minimum, median, p99, maximum.
- It records the machine facts that a number depends on: the core, the core
  type, the cache sizes, the page size.
- Later, it holds the probes for the one memory pool of the GB10.

## The rule

The owner writes each part by hand the first time, inside the project that
needs it. When the part works, he moves it here. Later projects use it from
here.

## The parts and the project that adds each part

| Part | Added in | Status |
|---|---|---|
| A timer and the spread (min, median, p99, max) | Project 1, stage 1 | Not started |
| Machine facts: core, cache sizes, page size | Project 1, stage 1 | Not started |
| Hardware counters with `perf stat` | Project 1, stage 1 | Not started |
| A thread harness with core pinning | Project 2 | Not started |
| A GPU timer: launch cost apart from run time | Project 2 | Not started |
| A latency histogram for single events | Project 3 | Not started |

## The GB10 questions

These questions come from the earlier benchmark plan. A project answers one
of them when its work touches the question. The answers go in the project log
and in a short table here.

| Question | Answer | Project |
|---|---|---|
| Does a copy with `cudaMemcpy` cost more than direct access by the kernel? | | |
| What does a kernel pay to read `std::vector` data? | | |
| When does a page migration occur, and what does it cost? | | |
| What does a standard C++ parallel algorithm cost on the GPU? | | |
| Does a cache line that the CPU and the GPU share cause contention? | | |

## The benchmark traps

Each number in this repo must pass these checks.

1. The compiler did not delete the work. Use the result.
2. The benchmark ran on one named core.
3. The first run is not in the result, or it is reported apart.
4. The spread is in the report, not only one number.
5. The prediction is in the log before the run.
