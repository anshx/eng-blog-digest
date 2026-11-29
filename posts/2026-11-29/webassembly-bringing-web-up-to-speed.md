---
title: "Bringing the Web up to Speed with WebAssembly"
source: https://dl.acm.org/doi/10.1145/3062341.3062363
author: Andreas Haas, Andreas Rossberg, Derek Schuff, Ben Titzer, JF Bastien, Dan Gohman, Luke Wagner, Alon Zakai, Michael Holman
company: Google / Mozilla / Apple / Microsoft (W3C WebAssembly CG)
date_posted: 2017-06-18
date_digested: 2026-11-29
tags: [compilers, security, type-systems, sandboxing, bytecode, webassembly]
---

# Bringing the Web up to Speed with WebAssembly

## What's new to learn

1. **Structured control flow as a type-safety mechanism**: By using `block`/`loop`/`if-else` instead of arbitrary gotos, Wasm makes execution-safety provable via a single-pass type check — the same insight behind Dijkstra's structured programming argument, but here the goal is a *machine-checkable proof of memory safety*, not readability.

2. **Linear memory as the entire sandboxing story**: All Wasm memory is a contiguous, bounds-checked byte array accessible only through explicitly typed load/store instructions. Any "bug" in Wasm can only corrupt bytes inside that one array — the host's code, stack, and heap are structurally unreachable.

3. **Tables as capability substitution for raw pointers**: Indirect function calls go through an integer-indexed typed table, not raw code addresses. This eliminates code-injection attacks across the sandbox boundary without any runtime scanning.

## Prerequisites

- Basic understanding of how native code executes: stack frames, return addresses, registers
- Familiarity with why sandboxing matters: untrusted plugin code, browser hostile scripts, edge workers running third-party Wasm
- Some exposure to type systems (knowing that "type error at compile time" differs from "segfault at runtime" is enough)

## The core idea

WebAssembly is **proof-carrying bytecode**: any module that passes validation is provably memory-safe and sandbox-contained. Unlike native code (which you must run in a separate OS process to sandbox), Wasm can execute *in the same address space* as the host, with safety guaranteed by the type checker run once at load time, not by hardware isolation.

The key insight: **the type rules are the safety proof**. When the browser's Wasm validator runs, it constructs a type derivation that constitutes a formal proof that the program cannot read or write memory outside its linear memory region, cannot call functions with wrong argument types, and cannot jump to arbitrary addresses. If the derivation fails, the module is rejected before any code runs. If it succeeds, no further safety checks are needed during execution (beyond the one bounds check per memory access, which hardware can elide on 64-bit platforms with virtual-address tricks).

This is the same philosophy as the eBPF verifier — safety by proof at load time rather than safety by isolation at runtime — but using a richer type system instead of bounded abstract interpretation.

## Mechanics

### Module structure

A Wasm binary is a sequence of sections, each with a type code, byte length, and payload. Sections can be validated in a single forward streaming pass:

| Section | Contents |
|---------|----------|
| Type | Function signatures (e.g., `(i32, i64) → i32`) |
| Import | External host functions, memories, tables, globals needed |
| Function | Per-function pointers into the Type section |
| Table | Typed arrays of function references for indirect calls |
| Memory | Declares one linear memory and its initial/max page count |
| Global | Mutable or immutable global variables |
| Export | Named bindings of functions/memories/tables visible to the host |
| Code | Bytecode bodies for each function (locals + instructions) |
| Data | Initial byte contents for linear memory |

There is exactly **one linear memory** per module (the memory64 proposal extends this to 64-bit addressing). Every memory access instruction carries an alignment hint and a constant offset; the runtime adds `base_addr + offset + size ≤ memory_size` as the sole bounds check.

### The type system and single-pass validation

Wasm's types are minimal: `i32`, `i64`, `f32`, `f64` (and `v128` for SIMD). The type checker maintains a **stack of abstract value types** and an **implicit block label stack** as it scans forward through each function's bytecode.

Each instruction consumes and produces values according to a fixed rule. For example:

```
i32.add : [i32, i32] → [i32]  (pops 2 i32s, pushes one)
i32.load: [i32] → [i32]       (pops an address, pushes a loaded value)
```

The validator simply checks that the stack depth and types match the instruction's expected inputs at every step. If not, validation fails.

**Structured control flow** is what makes this a *single forward pass*:

```wasm
block $b (result i32)   ;; declares: this block leaves one i32 on exit
  i32.const 42
  br_if $b              ;; jump to end of $b if stack top is nonzero;
  i32.const 7           ;; stack at both join points has type [i32]
end                     ;; label $b is resolved here — stack type known in advance
```

A `br i` transfers to the nearest enclosing block at nesting depth `i`. Because the target is always a structurally-declared block at a lexically-outer scope, the validator *knows the target's stack type before seeing the branch*. It was declared right there in the `block` construct's result type. No backward analysis needed; no second pass; no iterative data-flow fixpoint.

This is exactly why `goto` to arbitrary labels was banned. With `goto`, you would need to find all predecessors of the target label, unify their stack types, and iterate until fixpoint — O(n²) in the number of branches. With structured control flow, every join point is a declared block, and the join type is known from the declaration, making type propagation O(n) in bytecode size.

### Linear memory model

A module's linear memory is a contiguous byte array owned by the host. Wasm code can:
- Load from it (`i32.load8_s`, `i64.load`, `f32.load`, etc.)
- Store to it (`i32.store16`, `i64.store`, etc.)
- Grow it in units of 64 KiB pages (`memory.grow`)
- Query its current size (`memory.size`)

It cannot:
- Form a pointer to anything outside the array (there is no pointer type; integers are integers)
- Access the host's stack, heap, or code pages
- Take the address of a local variable (locals live in Wasm's virtual register file, not in the linear memory)

The host allocates the linear memory at a known virtual address. On 64-bit platforms with large virtual address spaces, the host can place a 4 GiB guard region after the array, making the bounds check a hardware page fault rather than a conditional branch — zero runtime overhead for the common non-out-of-bounds case.

### Tables and indirect calls

Wasm has two ways to call a function:

**Direct call**: `call $func_index` — calls the function at a statically-known index. Type-checked at validation time. No runtime overhead beyond the call instruction.

**Indirect call**: `call_indirect $type_index` — pops an integer index from the stack, looks it up in a table, and checks at runtime that the found function matches the declared type signature `$type_index`. If the check fails, it traps.

This design prevents two attacks:
1. **Code injection**: An attacker who controls the integer index can only call functions that were explicitly placed in the table. There is no way to forge a pointer to arbitrary code — the table holds function references, not raw addresses.
2. **Type confusion**: Even if the attacker controls the index, the runtime type check ensures the called function accepts the right argument types. A function expecting `(i32, f64)` cannot be called as `(i32, i32)`.

This is a **capability model**: a Wasm module can only access the functions its imports declare, the memory the host grants, and the tables explicitly constructed. There is no ambient authority — no implicit access to file I/O, the DOM, the network, or the clock. WASI (WebAssembly System Interface) defines a standard set of importable functions for system calls, with per-capability grants rather than the POSIX "inherit everything from the parent process" model.

### Compilation and execution

Because validation is a single pass, compilation can begin before the entire module is downloaded ("streaming compilation"). A JIT compiler (like V8's Turbofan or SpiderMonkey's IonMonkey) or AOT compiler (like Cranelift) lowers Wasm to native machine code instruction-by-instruction. The structured control flow maps cleanly to native conditional branches; the operand stack maps to physical registers via standard register allocation (which the archive's most recent entry covers for ZJIT); linear memory accesses compile to a base-register-plus-offset pattern with the guard-page trick absorbing the bounds check.

The result: JIT-compiled Wasm runs at ~1.5× native speed for compute-bound workloads. The overhead is dominated by the bounds check on memory accesses that the hardware guard page cannot absorb (e.g., stores at exact page boundaries) and the type check on indirect calls.

## Where it breaks

1. **GC languages pay a tax**: Languages with garbage collectors (Kotlin, Python, OCaml) must compile their own GC into the Wasm binary, bloating size and adding GC overhead that runs inside the Wasm sandbox. The Wasm GC proposal (now in V8/SpiderMonkey) adds managed typed references so GC languages can use the host's collector — but it also significantly complicates the type system (recursive type definitions, downcasts, allocations).

2. **Multi-threaded Wasm is architecturally limited**: The Threads proposal adds shared linear memory and atomic instructions. But Wasm's type system has no first-class threads or synchronization primitives — all parallelism must be built from raw atomics, the same way POSIX pthreads builds everything from futexes. The result is memory-model-aware Wasm code is hard to write correctly.

3. **No SIMD generality**: The SIMD proposal adds 128-bit vector instructions (`v128`). That covers SSE4.2/NEON well, but not AVX-512 or AMX tile operations. ML kernels that need 512-bit width or 2-D matrix operations must fall back to scalar code or use custom host functions.

4. **Startup latency for large modules**: Validating and compiling a 10 MB Wasm module (not uncommon for a C++ game or Figma's renderer) takes hundreds of milliseconds. Tiered compilation (validate → baseline interpreter → optimizing JIT) reduces first-byte-to-execution latency but introduces warm-up variability.

5. **WASI is not POSIX**: Programs written for POSIX (expecting `fork`, `select`, `mmap` with executable pages, signals) require adaptation to WASI's capability-based API. Some syscalls (executable page mapping, signal delivery, `fork`) are fundamentally incompatible with Wasm's sandbox model.

## Why it works (the deeper principle)

WebAssembly is an instance of **proof-carrying code** (Necula, 1997): the idea that a program can carry a proof of its own safety, allowing the execution environment to verify the proof once at load time and then run without further checks.

Classical PCC attaches a formal proof object to native machine code. WebAssembly takes a lighter approach: the type system IS the proof. Because Wasm's type rules are constructive — each rule produces a type judgment rather than just checking one — validation of a function body is literally proof construction. The type derivation produced by the validator is the proof that the function is memory-safe.

The enabling design decision is **structured control flow**. It makes the control-flow graph (CFG) a tree rather than an arbitrary DAG, which means:
- The type lattice for each join point is declared by the enclosing block, not computed by fixed-point iteration
- Validation is O(n) in bytecode size, with no backtracking
- The type system can be **sound** (no false negatives) and **decidable** (provably terminates)

Arbitrary `goto` breaks all three. With unrestricted jumps, type propagation must iterate over the CFG until fixpoint — the standard "reaching definitions" / "available expressions" analyses from compiler theory. For type safety this requires the type lattice at every join point to converge, which may require multiple passes, and in general for unstructured bytecode with arbitrary back edges this is impossible to do in one pass.

The connection to other ideas in the archive:
- **eBPF (Jul 8)**: same goal (kernel safety at load time), different mechanism (bounded abstract interpretation of linear imperative code vs. type checking of structured bytecode). eBPF allows backward jumps and uses abstract interpretation to over-approximate reachable states; Wasm disallows backward jumps between blocks and uses a precise type system.
- **Linear types / Rust ownership (not yet in archive)**: Wasm's type system is a "simple type system" (types don't track aliasing). Linear types would additionally prove the absence of use-after-free within the sandbox — Wasm doesn't go that far; it only proves memory-safe access to the linear memory, not absence of logical bugs within it.
- **Cranelift/Copy-and-Patch JIT (Aug 2)**: compilation of structured Wasm bytecode is exactly what Copy-and-Patch targets — each Wasm opcode maps to a stencil, operand stack values become operand bindings.
- **FlexAttention (Oct 28)**: the "algorithm/schedule separation" principle — Wasm separates *what the computation does* (the type-safe bytecode semantics) from *how it executes* (the backend's code generation strategy), just as FlexAttention separates the score function from the tiling schedule.

## Going deeper

1. **WebAssembly Specification** (webassembly.github.io/spec) — the formal syntax, type rules, operational semantics, and soundness proof. The type rules section is a readable single-screen summary of the entire validation algorithm.
2. **"Memory Safety Without Garbage Collection"** (Rust blog + The Rustonomicon) — how linear types and borrow checking achieve finer-grained memory safety than Wasm's sandbox model, within a single process.
3. **"Wasmtime: A WebAssembly Runtime"** (bytecodealliance.github.io/wasmtime) — an open-source Wasm runtime in Rust using Cranelift for native compilation, with WASI support and a formal security review; best starting point for Wasm outside the browser.
