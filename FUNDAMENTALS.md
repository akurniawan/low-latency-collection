# The twelve fundamentals

These are the items that an interview tests and that the job uses each day.
The first three projects exist to fix them. Each fundamental appears in more
than one project, in a different form.

All other topics go to the list "Note and revisit" at the end of this file.

## The steps for one fundamental

- **Learn:** the first project that teaches it. Support is guided.
- **Recite:** a later project needs it again. He writes it with no look at the
  old code.
- **Remember:** a third project needs it. He uses it from memory.

A fundamental is complete when it reaches level 4 in the "Remember" step.
The four levels are in `CLAUDE.md`.

## The plan

| # | Fundamental | 1 Matrix multiply | 2 k-means (threads, then GPU) | 3 Tick queue and order book |
|---|---|---|---|---|
| 1 | Cache and locality | Learn | Recite | Remember |
| 2 | Pages and the TLB | Learn | Recite | Remember |
| 3 | The pipeline | Learn | Recite | Remember |
| 4 | SIMD | Learn | Recite | |
| 5 | Assembly | Learn | Recite | Remember |
| 6 | Measurement | Learn | Recite | Remember |
| 7 | The optimizer | Learn | Recite | Remember |
| 8 | Atomics and memory order | | Learn | Recite |
| 9 | Threads and the OS | | Learn | Recite |
| 10 | The GPU model | | Learn | |
| 11 | Allocation and ownership | | | Learn |
| 12 | Data structures on the cache | | | Learn |

The project after these three must recite SIMD, the GPU model, allocation,
and data structures first.

## The status

`/gate` and `/review` update this table. The value is the level reached,
from 1 to 4. An empty cell means "not started".

| # | Fundamental | Project 1 | Project 2 | Project 3 | Last used |
|---|---|---|---|---|---|
| 1 | Cache and locality | | | | |
| 2 | Pages and the TLB | | | | |
| 3 | The pipeline | | | | |
| 4 | SIMD | | | | |
| 5 | Assembly | | | | |
| 6 | Measurement | | | | |
| 7 | The optimizer | | | | |
| 8 | Atomics and memory order | | | | |
| 9 | Threads and the OS | | | | |
| 10 | The GPU model | | | | |
| 11 | Allocation and ownership | | | | |
| 12 | Data structures on the cache | | | | |

## What each fundamental means

1. **Cache and locality.** Why the same loop is fast or slow. Cache lines,
   cache levels, blocking, false sharing.
2. **Pages and the TLB.** What a page fault and a TLB miss cost. Huge pages.
3. **The pipeline.** Branch prediction. Independent work that runs in parallel
   in one core.
4. **SIMD.** One instruction on many values. When the compiler refuses.
5. **Assembly.** He reads what the machine runs. A64 on this machine.
6. **Measurement.** The spread and not the mean. The counters. Prediction
   before measurement.
7. **The optimizer.** What the compiler does to the code. The cost of an
   abstraction.
8. **Atomics and memory order.** Data races, false sharing, the lock-free
   queue.
9. **Threads and the OS.** What a context switch and a system call cost.
10. **The GPU model.** Warps, memory tiers, the launch cost.
11. **Allocation and ownership.** Why the hot path does not allocate.
12. **Data structures on the cache.** Flat arrays against pointers.

## Note and revisit

These topics wait. When he meets one, he adds a line here and continues.

- IR, SSA, rewrites, and automatic differentiation. These lead the set of
  projects after the first three.
- The network path and kernel bypass.
- Template depth and the C++20 features.
- CUDA graphs and tensor cores.
