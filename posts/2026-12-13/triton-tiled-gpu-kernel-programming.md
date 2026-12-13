---
title: "Triton: An Intermediate Language and Compiler for Tiled Neural Network Computations"
source: https://openai.com/index/triton/
author: Philippe Tillet, H. T. Kung, David Cox (paper); OpenAI (blog)
company: OpenAI / Harvard
date_posted: 2021-07-28
date_digested: 2026-12-13
---

# Triton: An Intermediate Language and Compiler for Tiled Neural Network Computations

## What's new to learn

- **Block-level GPU programming**: instead of coordinating individual threads, the programmer describes operations on *tiles* (rectangular blocks of data); Triton's compiler maps tiles to warps, shared memory, and registers automatically.
- **`tl.program_id` as the atomic unit of work**: each running instance of a Triton kernel "owns" exactly one output tile, indexed by one or more program IDs — this is the multi-dimensional counterpart of a CPU thread ID, but at tile granularity.
- **Autotuning as first-class API**: `@triton.autotune` treats block-size configurations as compile-time hyperparameters to search over, fusing the choice of hardware-specific tiling strategy into the kernel definition itself.

## Prerequisites

- GPU thread hierarchy: threads → warps (32 threads, lockstep execution) → thread blocks (up to 1024 threads, shared memory) → grid. Standard CUDA background.
- GPU memory hierarchy: registers (1 cycle), L1/shared memory on-SM (~30 cycles), L2 cache (~80 cycles), HBM global memory (~300 cycles). Knowing *why* tiling matters requires knowing these numbers.
- Matrix multiplication tiling: the idea that C = A × B can be computed one BLOCK_M × BLOCK_N output tile at a time by iterating over K and accumulating partial products. Blocking for cache is the foundational technique.

## The core idea

CUDA forces the programmer to think in individual threads. For a blocked matrix multiply, that means manually computing which element each thread owns, tiling loops to exploit shared memory, barrier-synchronizing warps, and hand-laying out data to avoid bank conflicts. The result is correct but describes *how* to compute at the hardware's native level of indirection, not *what* to compute at the algorithm's level.

Triton raises the abstraction level by one step. A Triton kernel is a *block program*: it describes what should happen to **one tile** of its output. The program runs in parallel across as many tiles as the output has, indexed by `tl.program_id`. The compiler is responsible for decomposing each tile operation into thread-level SIMT instructions, managing shared memory allocation, issuing synchronization barriers, and coalescing global memory accesses.

The result looks like this for a vector addition:

```python
@triton.jit
def add_kernel(x_ptr, y_ptr, out_ptr, n, BLOCK: tl.constexpr):
    pid = tl.program_id(axis=0)                      # which tile am I?
    offsets = pid * BLOCK + tl.arange(0, BLOCK)      # my tile's indices
    mask = offsets < n                               # guard last partial tile
    x = tl.load(x_ptr + offsets, mask=mask)
    y = tl.load(y_ptr + offsets, mask=mask)
    tl.store(out_ptr + offsets, x + y, mask=mask)
```

There is no mention of threads, warps, shared memory, or barriers. The programmer says: "here are my tile's element addresses, load them, add them, store them back." Triton compiles that to a CUDA kernel that runs efficiently on whatever GPU is available.

For a matmul, each kernel instance owns one `[BLOCK_M, BLOCK_N]` output tile and iterates over the K dimension in steps of `BLOCK_K`, accumulating partial products:

```python
@triton.autotune(
    configs=[
        triton.Config({'BM': 128, 'BN': 128, 'BK': 32}, num_warps=4, num_stages=4),
        triton.Config({'BM':  64, 'BN':  64, 'BK': 32}, num_warps=4, num_stages=4),
    ],
    key=['M', 'N', 'K'],
)
@triton.jit
def matmul_kernel(a_ptr, b_ptr, c_ptr, M, N, K,
                  stride_am, stride_ak, stride_bk, stride_bn, stride_cm, stride_cn,
                  BM: tl.constexpr, BN: tl.constexpr, BK: tl.constexpr):
    pid = tl.program_id(0)
    pid_m = pid // tl.cdiv(N, BN)
    pid_n = pid  % tl.cdiv(N, BN)

    offs_m = pid_m * BM + tl.arange(0, BM)
    offs_n = pid_n * BN + tl.arange(0, BN)
    offs_k = tl.arange(0, BK)

    a_ptrs = a_ptr + offs_m[:, None] * stride_am + offs_k[None, :] * stride_ak
    b_ptrs = b_ptr + offs_k[:, None] * stride_bk + offs_n[None, :] * stride_bn

    acc = tl.zeros((BM, BN), dtype=tl.float32)
    for k in range(0, tl.cdiv(K, BK)):
        a = tl.load(a_ptrs, mask=offs_k[None, :] < K - k * BK, other=0.0)
        b = tl.load(b_ptrs, mask=offs_k[:, None] < K - k * BK, other=0.0)
        acc = tl.dot(a, b, acc)
        a_ptrs += BK * stride_ak
        b_ptrs += BK * stride_bk

    c_ptrs = c_ptr + offs_m[:, None] * stride_cm + offs_n[None, :] * stride_cn
    tl.store(c_ptrs, acc.to(tl.float16), mask=(offs_m[:, None] < M) & (offs_n[None, :] < N))
```

`tl.dot` maps directly to Tensor Core `WMMA`/`WGMMA` instructions. The programmer sees a tile-level matrix multiply; the compiler generates the warp-synchronized, register-tiled instruction sequence.

## Mechanics

**Compilation pipeline.** A `@triton.jit` function is compiled JIT when first called with a particular set of `tl.constexpr` values. The stages are:

1. **Python AST → Triton-IR**: a typed, single-static-assignment IR where every value is a shaped tensor. Loop structure is preserved; no hardware concepts yet.
2. **Triton-IR → Triton-GPU-IR (TTGIR)**: hardware layout information is attached. TTGIR encodes how each tensor is distributed across warps (e.g., each warp owns a `[16, 8]` register fragment of a `[128, 64]` tile), memory access patterns, and software-pipeline staging.
3. **TTGIR → LLVM IR → PTX → CUBIN**: standard LLVM backend targeting the connected GPU's compute capability.

Each step is an MLIR dialect transformation. The key passes in the TTGIR stage are:
- **Coalescing**: reorder tensor layouts so global memory accesses by adjacent threads access adjacent bytes (128-byte transaction alignment for optimal HBM throughput).
- **Shared memory allocation**: decide which tiles to stage through shared memory and insert `barrier()` instructions.
- **Software pipelining**: overlap HBM loads of iteration `k+1` with Tensor Core execution of iteration `k`, using double-buffering in shared memory.

**Block-level data-flow analysis.** TTGIR can prove that all threads in a warp access a contiguous aligned region, making it safe to issue a single coalesced load. It tracks "tensor layouts" as compile-time metadata — if you write `tl.load(a_ptrs)` and `a_ptrs` has a strided layout that the compiler knows is contiguous per-warp, the backend issues a vectorized `ld.global.v4` instead of 32 separate scalar loads.

**Autotuning.** `@triton.autotune` accepts a list of `triton.Config` objects. Each config specifies `tl.constexpr` values (`BM`, `BN`, `BK`) and launch parameters (`num_warps`, `num_stages`). On the first call with a unique `key` tuple (e.g., `(M, N, K)` for matmul), Triton benchmarks every config and caches the fastest. `tl.constexpr` parameters are literal constants in the generated PTX, so changing them produces a different compiled kernel binary — not a runtime branch.

**Launch grid.** The host side:

```python
def matmul(a, b):
    M, K = a.shape; _, N = b.shape
    c = torch.empty((M, N), device=a.device, dtype=torch.float16)
    grid = lambda meta: (triton.cdiv(M, meta['BM']) * triton.cdiv(N, meta['BN']),)
    matmul_kernel[grid](a, b, c, M, N, K, ...)
    return c
```

`grid` is a function of `meta` (the winning autotuned config). The number of program instances equals the number of output tiles. CUDA's block scheduler distributes them across SMs.

**L2 cache optimization.** Plain row-major tile ordering (tile `(0,0)`, then `(0,1)`, ...) makes consecutive programs share the same A row but different B columns, so B tiles are never reused. Grouping `GROUP_SIZE_M` rows of tiles and iterating column-major within each group makes consecutive programs share the same B column *and* adjacent A rows, boosting L2 reuse from ~220 to ~245 TFLOPS on A100.

## Where it breaks

**Block sizes must be powers of two.** `tl.arange(0, N)` requires `N` to be a power of two. This constrains tile shapes and forces padding/masking for non-power-of-two dimensions, adding code complexity.

**Irregular data structures.** Triton assumes all data is in dense, strided tensors. Sparse matrices, ragged arrays, and graph-structured data require manual workarounds (packing, padding, custom indexing).

**Producer-consumer warp specialization.** Until very recently, Triton couldn't express the pattern where some warps are dedicated to loading (using TMA) and others to computing (using WGMMA). This "warp specialization" (covered in the archive) requires a producer/consumer split that Triton's compiler now supports via `tl.async_commit_group` and persistent kernels, but it is not yet as ergonomic as hand-written CUTLASS code.

**Complex control flow within a tile.** If-else conditions inside the tile loop cause divergence across the block program's elements, which Triton handles via masked execution — but the semantics require all branches to be side-effect-free for elements that don't participate, which is subtle.

**Autotuning is per-(shape, constexpr-key).** The first call for a novel shape benchmarks all configs, adding latency. Dynamic shapes in production systems can generate thousands of cache-miss keys.

## Why it works

The deeper principle is **algorithm/schedule separation**, the same design that powers Halide (image processing), SQL (relational algebra over query plans), and high-level synthesis (HLS) tools.

The programmer expresses the *algorithm*: "compute one output tile by iterating over the reduction dimension." The compiler chooses the *schedule*: how many warps per tile, which tiles to double-buffer in shared memory, in what order to issue loads and compute to maximize instruction-level parallelism.

This separation works because the GPU memory hierarchy has a stable structure:
- Registers (fastest, per-thread): hold the accumulator `acc` in the K loop.
- Shared memory / L1 (fast, per-SM): double-buffer tiles of A and B.
- HBM (slowest): source and destination of `tl.load`/`tl.store`.

A tile operation naturally maps to this hierarchy: load a tile from HBM to shared memory, compute in registers, write back. The compiler's job is to prove that the programmer's tile description is safe to execute this way, then emit the instructions. Because the tile abstraction matches the hardware abstraction, there is no semantic gap to bridge.

This is *also* why FlashAttention 1, 2, and 3 are all written in Triton. Fused attention is exactly a tile program: iterate over KV blocks, accumulate the softmax-weighted value sum in registers, using a running (max, sum) tuple to defer the normalization. Triton compiles this naturally; writing the same thing in CUDA requires hundreds of lines of explicit warp coordination.

The comparison to x86 intrinsics is instructive. SIMD intrinsics let you say "vectorize this loop" but you are still manually managing register layout and instruction selection. Triton does for GPU tiles what intrinsics do for CPU SIMD lanes, then adds one more layer: the compiler chooses the tile size itself via autotuning, automating the equivalent of loop unroll-factor selection.

## Going deeper

- **FlashAttention source code** (github.com/Dao-AILab/flash-attention): the canonical example of a production Triton kernel — fused attention with online softmax, written directly in Triton, reaching peak Tensor Core utilization.
- **Tillet et al., "Triton: An Intermediate Language and Compiler for Tiled Neural Network Computations"** (MAPL 2019): the original academic paper with formal semantics for the block program model, the data-flow analysis that proves layout safety, and the auto-tuner design.
- **Halide paper (Ragan-Kelley et al., PLDI 2013)**: the foundational reference for algorithm/schedule separation — Triton is Halide applied to GPU tile programs instead of image pipelines.
