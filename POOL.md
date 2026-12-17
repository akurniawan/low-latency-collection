# The project pool

The list of projects has no end. This file holds the projects that can come
after the first three.

## The rules

- A project is one algorithm of about the size of k-means.
- About 80% of the time goes to projects that move him toward one of three
  roles: low latency, ML compiler, performance engineer.
- About 20% of the time is a free pick: an algorithm from the wild, and how to
  make it scale.
- Each new project must use fundamentals from the projects before it. See
  `FUNDAMENTALS.md`.
- The level increases as the projects continue.

## The levels

1. One thread, one mechanism.
2. Two mechanisms together.
3. SIMD, parsing, or program analysis.
4. Lock-free code or compiler search.
5. Machine-code or kernel generation.

## The projects that are planned after the first three

These came from the first map. They have no order yet and no dates.

| Project | Role | What it adds |
|---|---|---|
| Rolling signals (EMA, windows) | ML compiler | Parse to an IR, SSA form, rewrites, code generation with C++ templates |
| Logistic regression (training) | ML compiler | Tensor IR with shapes, fusion pass, automatic differentiation, CUDA code generation |
| Feed parser | Low latency | UDP multicast, core isolation, the hot-path rules, timestamps and replay |
| Inference on each tick | Low latency | CPU against GPU crossover, batching against first-item latency, the end-to-end p99 |

## Algorithms hidden in plain sight

| Algorithm | Where it hides | Role | What it teaches | Level |
|---|---|---|---|---|
| HdrHistogram | Each p99 number that you report | Performance | Log buckets, bit tricks, no allocation | 1 |
| Timing wheel | Linux kernel timers, order timeouts | Low latency | O(1) timers, slots that fit the cache | 2 |
| Swiss table hash map | Abseil and the Rust standard library | Performance | SIMD probing, cache lines, load factor | 2 |
| Piece table or rope | The text buffer of a code editor | Performance | Tree layout, cache misses, allocation | 2 |
| Seqlock | Linux clock reads, market-data snapshots | Low latency | Memory orders, retry loops, torn reads | 3 |
| SIMD JSON parser | Each web API response | Performance | Branchless parsing, NEON byte classes | 3 |
| Incremental parser | Code folding and highlights on each key press | ML compiler | Parsing, tree reuse, a time budget per key | 3 |
| Linear-scan register allocation | JIT compilers such as HotSpot C1 | ML compiler | Liveness analysis, intervals, spills | 3 |
| SSA with dominators | LLVM and GCC | ML compiler | Control-flow graph, dominance, phi nodes | 3 |
| HNSW vector index | Each vector database | Performance | Graph search, SIMD distance, cache misses | 3 |
| Chase-Lev deque | Thread pools such as Rayon | Low latency | Work stealing, ABA, memory reclamation | 4 |
| Equality saturation (e-graph) | Cranelift and the egg library | ML compiler | Union-find, hash-consing, cost extraction | 4 |
| Schedule language (Halide idea) | Camera pipelines in phones | ML compiler | Algorithm apart from schedule, loop transforms | 4 |
| Copy-and-patch JIT | The CPython 3.13 JIT | ML compiler | Stencils, machine code, instruction selection | 5 |
| Fused attention kernel | Each LLM inference call | ML compiler | Fusion, tiling, GPU memory tiers | 5 |

## Ideas with no row yet

- Attention with a KV cache.
- LDA topic clustering.
