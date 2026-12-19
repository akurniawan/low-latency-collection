# Project 1: matrix multiply

You multiply two square matrices of `float`. The arithmetic stays the same in
each version. Only the order of the work and the instructions change. The
project shows how much time the machine can lose or save for the same result.

All code is C++. The machine is the DGX Spark.

## The fundamentals

| Fundamental | Step in this project | Support |
|---|---|---|
| 1 Cache and locality | Learn | Guided |
| 2 Pages and the TLB | Learn | Guided |
| 3 The pipeline | Learn | Guided |
| 4 SIMD | Learn | Guided |
| 5 Assembly | Learn | Guided |
| 6 Measurement | Learn | Guided |
| 7 The optimizer | Learn | Guided |

## The rules

- You write the code in the Build lines by hand. Claude Code does not write it.
- You write each prediction in `LOG.md` before you measure.
- One step is one session. A session of 25 minutes is a complete session.
- There are no dates. Do the next step when you sit down.
- Run `/check <stage>` at the end of each stage. Run `/gate` at the end.

## The drill questions

You answer these at the gate, with no notes.

1. The fastest version and the simple version do the same arithmetic. Where
   does the time go in the simple version?
2. **Run to run:** the same binary gives different times. Name three machine
   causes, and the counter or tool that shows each one.
3. **Edit to edit:** which small changes to the source change the speed by a
   large amount? What does the cache or the compiler do in each case?

## The layout

```
projects/01-matmul/
  PROJECT.md     this file
  LOG.md         your predictions, your numbers, the check results
  src/           your code
```

The shape of each multiply function is the same. The matrices are row-major
arrays of `n * n` values. The caller sets `c` to zero.

```cpp
void matmul_ijk(const float *a, const float *b, float *c, int n);
```

Use raw pointers for the multiply functions. The pointer form keeps the
aliasing question in view for stage 3.

---

## Stage 1: the simple loop

**Fundamentals:** cache and locality, measurement.

**Build:** three versions of the simple loop (`ijk`, `ikj`, `jki`), a test,
and a timer that reports the spread.

**Read first:**
- Drepper, *What Every Programmer Should Know About Memory*, sections 3.1 and
  3.2: the cache in the big picture, and cache operation at a high level.
- Drepper, section 6.2.1, the first part only: the matrix multiply example.
  Stop where the text starts to change the code.

**Read if stuck:**
- Your note `cpp-autovectorization-checklist` in the Claude project, section 8,
  for the compiler flags.
- Gregg, *Systems Performance*, chapter 12, for the benchmark traps.
- `bench/README.md` in this repo, the list of benchmark traps.

**Steps:**

1. **Set up.** Clone this repo on the Spark. Write `matmul_ijk` in
   `src/matmul.cpp` and compile it with `g++`. Write a test that multiplies two 2 by 2 matrices and
   compares the result with values that you calculate by hand.
2. **Write the timer.** Use `std::chrono::steady_clock`. Run the
   function 11 times. Discard the first run. Print the minimum, the median,
   and the maximum, in nanoseconds for each inner-loop iteration.
3. **Record the machine facts.** Run `lscpu`. Read the files in
   `/sys/devices/system/cpu/cpu0/cache/`. Write in the log: the core types,
   the size of each cache level, the size of a cache line. Choose one core for
   all runs and use `taskset -c`.
4. **Predict.** The three loop orders are `ijk`, `ikj`, and `jki`. For
   `n = 1024`, write which one is the fastest and which one is the slowest.
   Write one reason for each. Do not run code in this session.
5. **Measure.** Write `matmul_ikj` and `matmul_jki`. Measure the three
   versions at `n` = 256, 512, and 1024. Put the table in the log, next to
   your prediction.
6. **Explain with the cache.** For each loop order, mark which array the
   inner loop reads along a row and which one down a column. Count the cache
   lines that 16 inner iterations touch. Write the three counts in the log.
7. **Check with a counter.** Run `perf list` and find the cache-miss events.
   Run `perf stat` on `ijk` and on `ikj`. Write the counts. Do the counts
   agree with step 6?

**Check:**
- The number: the time of `ijk` divided by the time of `ikj`, at `n = 1024`.
- The question: why does this ratio increase when `n` increases?

---

## Stage 2: blocking

**Fundamentals:** cache and locality, pages and the TLB.

**Build:** a blocked version with a block size that you can set, and a sweep
of the matrix size.

**Read first:**
- Drepper, section 3.3.1: associativity. Read it before step 6.
- Drepper, section 6.2.1, the rest: the changes to the code.
- Drepper, sections 4.1 to 4.3: address translation and the TLB. Read them
  before step 5.

**Read if stuck:**
- Drepper, section 6.2.4: how to help the TLB.
- Your note `cpumemory-annotation-run` in the Claude project.
- Hwu, Kirk, El Hajj, *Programming Massively Parallel Processors*, the chapter
  on matrix multiplication, for the idea of tiling.

**Steps:**

1. **Predict the steps.** Three matrices of `n * n` floats use `12 * n * n`
   bytes. From your cache sizes, calculate the values of `n` where the data
   stops fitting each cache level. Write them in the log.
2. **Measure the sweep.** Measure `ikj` for many values of `n` from 64 to
   2048. Report nanoseconds for each inner iteration. Mark where the time
   increases. Compare with step 1.
3. **Write the blocked version.** Read the second part of section 6.2.1 first.
   Write `matmul_blocked` with a block size `bs` as a parameter. Use the test
   from stage 1 to prove that the result is the same.
4. **Find the block size.** Predict the best `bs` from your cache sizes.
   Then measure `bs` = 8, 16, 32, 64, 128, 256 at `n = 2048`.
5. **Count the pages.** Find the page size with `getconf PAGESIZE`. For
   `jki` at `n = 2048`, calculate the number of pages that one pass of the
   inner loop touches. Find the TLB-miss event in `perf list` and measure
   `jki` against `ikj`.
6. **Change the size by one.** Predict the time of `jki` at `n` = 1023, 1024,
   and 1025. Measure. If the result surprises you, read section 3.3.1 again.
7. **Try huge pages.** Allocate the matrices with `std::aligned_alloc` and call
   `madvise` with `MADV_HUGEPAGE`. Measure `jki` at `n = 2048` again. Write
   what changed and what did not change.

**Check:**
- The number: the best block size, and its speed against `ikj` with no blocks.
- The question: the blocked version does the same number of multiplications.
  Why is it faster?

---

## Stage 3: SIMD and assembly

**Fundamentals:** assembly, SIMD, the optimizer.

**Build:** an inner loop that you write with NEON intrinsics, and your notes
on the assembly of two versions.

**Read first:**
- Arm, *Learn the architecture: A64 Instruction Set Architecture*, the parts
  on registers, on loads and stores, and on branches. Read them before step 1.
- Arm, *Learn the architecture: Introducing Neon*. Read it before step 4.

**Read if stuck:**
- Arm, *Learn the architecture: Optimizing C code with Neon intrinsics*.
- Your note `cpp-autovectorization-checklist`, sections 5 to 8.
- Compiler Explorer, with an ARM64 compiler, to see the assembly next to the
  source.

**The instructions that you need for this stage:**

| You see | It means |
|---|---|
| `x0` to `x30` | A 64-bit integer register. `w0` is its low 32 bits. |
| `s0`, `d0` | One `float`, one `double`. |
| `v0.4s` | A vector register that holds four floats. |
| `ldr`, `str` | Load from memory, store to memory. |
| `ldr s0, [x1], #4` | Load, then add 4 to the address register. |
| `fmul`, `fadd` | Multiply, add, on one value. |
| `fmadd s0, s1, s2, s3` | `s0 = s3 + s1 * s2`, on one value. |
| `fmla v0.4s, v1.4s, v2.4s` | `v0 = v0 + v1 * v2`, on four values. |
| `cmp` or `subs`, then `b.ne` | Compare, then jump back if not equal: the loop. |

**Steps:**

1. **Read your first loop.** Compile `ikj` with `-O1`. Use `objdump -d` and
   find the inner loop. Write each instruction in the log with its meaning.
2. **Find the vector loop.** Compile `ikj` with `-O3 -mcpu=native`. Find the
   inner loop again. How many floats does one pass process? Use the compiler
   report (`-fopt-info-vec` for GCC) to confirm.
3. **Predict for `ijk`.** The inner loop of `ijk` adds into one `float`.
   Does the compiler vectorize it at `-O3`? Write your answer and the reason.
   Then read the report with `-fopt-info-vec-missed`.
4. **Write the NEON loop.** Write the inner loop of `ikj` with intrinsics:
   `vld1q_f32`, `vfmaq_f32`, `vst1q_f32`. Process four floats in each pass,
   and write a scalar loop for the remainder. Prove the result with the test.
5. **Compare.** Measure your NEON version against the `-O3` version of the
   compiler. Read the two inner loops in assembly. Write the differences.
6. **Tell the compiler about aliasing.** The plain version gives the
   compiler no promise that `c` is apart from `a` and `b`. Read the report
   with `-fopt-info-vec-all` and find the lines about aliasing. C++ has no
   `restrict` keyword, but GCC and Clang accept `__restrict`. Predict what
   `__restrict` on the three pointers changes. Add it, read the report
   again, and measure.

**Check:**
- The number: the speed of the vector loop against the scalar loop at
  `n = 256` and at `n = 2048`.
- The question: one instruction processes four floats. Why is the gain not
  four times at `n = 2048`?

---

## Stage 4: the pipeline and the optimizer

**Fundamentals:** the pipeline, the optimizer, measurement.

**Build:** a dot product with several accumulators, a branch experiment, a
matrix class that tests the cost of an abstraction, and the final table of
all versions.

**Read first:**
- Agner Fog, *The microarchitecture of Intel, AMD and VIA CPUs*, the chapters
  on out-of-order execution and on branch prediction. The examples are x86.
  The ideas are the same on your core.

**Read if stuck:**
- Arm publishes a *Software Optimization Guide* for each core. Find the guide
  for your performance core and read the latency of `fmadd`.
- Your note `cpp-autovectorization-checklist`, sections 6 and 7: the
  floating-point case and the branch table.

**Steps:**

1. **Find the chain.** The inner loop of `ijk` is a dot product. Draw which
   value each `fmadd` needs before it can start. Predict the gain from four
   separate sums that you add at the end.
2. **Write the accumulators.** Write the dot product with 1, 2, 4, and 8
   accumulators in plain C++, with no intrinsics. Measure at a size that fits
   the L1 cache.
3. **Find the limit.** Where does the gain stop? Write a reason. Read the
   assembly to see if the compiler kept your accumulators apart.
4. **Let the compiler do it.** Compile the version with one accumulator with
   `-ffast-math`. Read the assembly. Compare the numeric result with the
   strict version. Write what the flag permits and what it can cost.
5. **Add a branch.** Skip the multiply when the value from `a` is zero. Fill
   `a` with 0%, 50%, and 100% zeros in random positions. Predict the three
   times. Measure with the branch-miss counter.
6. **Hide the access.** Write a small matrix class with `operator()(i, j)`.
   Measure three forms: the operator in the header, the operator in a second
   source file, and a virtual function. Then try link-time optimization.
   Read the assembly of each form.
7. **Make the final table.** List each version from all stages at
   `n = 1024`: the time, the gain against `ijk`, and the mechanism in five
   words. Mark the largest single gain.

**Check:**
- The number: the gain from accumulators, and the count where it stops.
- The question: why do more accumulators stop helping?

---

## The gate

Run `/gate` in a new Claude Code session. It has three parts: explain,
answer, predict.

**The gate list.** Claude Code chooses two changes that your log does not
show. You predict the number first.

- Change `float` to `double`.
- Change `n` from 1024 to 1000.
- Transpose `b` first, then use the `ijk` order.
- Compile with `-O2` in place of `-O3`.
- Pin the run to a core of the other type.
- Run two copies at the same time on two cores.
- Allocate with plain `malloc` in place of an aligned allocation.

## After the gate

- Move your timer to `bench/`. It is the first part of the GB10 bench.
- Project 2 uses blocking, SIMD, and the timer again. You write them again
  there, with no look at this code.
