# low-latency-collection

Anything I do related to low-latency study (CPU, GPU, asm, compiler, many else!!)

## How this repo works

I learn by building projects. Each project is one algorithm. Each project
teaches a group of fundamentals, and later projects use them again.

- `FUNDAMENTALS.md`: the twelve fundamentals and their status.
- `projects/`: one folder for each project. `PROJECT.md` is the specification
  and `LOG.md` is the record.
- `bench/`: the benchmark component that each project uses.
- `POOL.md`: the projects that can come later.
- `CLAUDE.md`: the rules for Claude Code in this repo. It examines my work.
  It does not write the core of a project.

## The first three projects

1. Matrix multiply: the machine on one thread.
2. k-means, with threads and then on the GPU: parallel work.
3. A tick queue and an order book: a small trading engine.

## The commands in Claude Code

- `/check <stage>`: the check at the end of a stage.
- `/gate`: the gate at the end of a project.
- `/review`: the summary for the weekly review.

## The machine

DGX Spark: GB10, ARM (AArch64), one memory pool for the CPU and the GPU.
All project code is C or C++. Python is only for a small probe: I run an
existing tool, print what it does, and then build the idea in C or C++.
