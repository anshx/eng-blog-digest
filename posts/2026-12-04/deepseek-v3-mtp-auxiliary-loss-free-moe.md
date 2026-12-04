---
title: "DeepSeek-V3 Technical Report"
source: https://arxiv.org/abs/2412.19437
author: DeepSeek-AI (Aixin Liu, Bei Feng, Bing Xue, Bingxuan Wang, et al.)
company: DeepSeek
date_posted: 2024-12-27
date_digested: 2026-12-04
---

# DeepSeek-V3 Technical Report

## What's new to learn

1. **Auxiliary-loss-free MoE load balancing** — a per-expert bias term, updated via a proportional online controller, steers routing toward balanced expert utilization without adding any auxiliary gradient to the training loss.

2. **Multi-Token Prediction (MTP)** — causal prediction heads trained to predict future tokens (depth 1, 2, … D ahead) provide denser training signal *and* produce ready-made speculative-decoding drafts at inference, with zero extra inference-time model training.

3. **Fine-grained FP8 mixed-precision training** — per-128-element-tile quantization (rather than per-tensor) enables FP8 matrix multiplications at scale while keeping numerical error bounded: the first validated FP8 training run on a model of this size.

## Prerequisites

Non-obvious prerequisites; assume the reader knows standard Transformer architecture:

- **Mixture-of-Experts (MoE)** — each token is routed to K of N "expert" FFN blocks; only K experts activate, keeping FLOPs proportional to K, not N. The routing is a learned top-K selection over affinity scores.
- **Multi-Head Latent Attention (MLA)** — DeepSeek-V2's KV-cache compression technique (covered in this archive): K and V are projected to a low-dimensional latent, reducing KV cache 71×. V3 inherits this directly.
- **Speculative decoding** — a small draft model proposes K tokens; the target model verifies them in one forward pass via rejection sampling, keeping output quality identical (covered in this archive).
- **Pipeline parallelism (1F1B / bubble-free variants)** — splitting model layers across pipeline stages and interleaving micro-batches to overlap forward and backward passes (covered via PipeDream in this archive).

## The core idea

DeepSeek-V3 is a 671B-parameter Mixture-of-Experts language model that activates 37B parameters per token (comparable to a 37B dense model in FLOPs). It inherits its attention mechanism (MLA) and MoE architecture (DeepSeekMoE) from V2 and R1, then adds two orthogonal training innovations:

**Innovation 1 — MoE without the balancing tax.** Standard MoE adds an *auxiliary load-balancing loss* to prevent expert collapse (all tokens routing to the same few experts). The problem: that auxiliary loss injects gradients that compete with the language-modeling objective, visibly hurting perplexity. DeepSeek-V3 replaces the auxiliary loss with a simple online proportional controller: each expert carries a scalar bias that shifts its routing score up or down based on whether it was over- or under-utilized in the last step. The bias only affects *which* experts are selected; the gating *weights* are still pure affinity scores. The balancing constraint is enforced through state, not gradients.

**Innovation 2 — training the speculative decoder for free.** MTP attaches D shallow "depth heads" to the main model, each trained to predict a token one step further ahead than the previous depth. During training, these heads add a small loss term. During inference, they produce D draft tokens in one forward pass, which the main model can verify in a single call — the same speculative decoding mechanism that normally requires a separate draft model, here generated at training time with no extra inference-time overhead.

Together: V3 is a case study in *training for inference* — using the training budget to create capabilities (balanced routing without quality penalty; built-in speculative drafts) that pay off at serving time.

## Mechanics

### Model architecture

| Dimension | Value |
|---|---|
| Total parameters | 671B |
| Activated per token | 37B |
| Transformer layers | 61 |
| Hidden dimension | 7168 |
| Attention heads | 128 |
| KV latent dimension (MLA) | 512 |
| Routed experts per FFN layer | 256 |
| Shared expert (always active) | 1 |
| Top-K routing | K = 8 |

### Auxiliary-loss-free load balancing in detail

Standard softmax routing assigns affinity scores s_{t,i} = softmax(u·W_r)_i to each expert i for token t. The top-K experts by s_{t,i} are selected; each expert's output is weighted by s_{t,i} / Σ_{j∈selected} s_{t,j}.

V3's change: a per-expert bias b_i is added to the **selection** criterion only:

```
selected = top-K(s_{t,i} + b_i  for all i)
gating_weight_i = s_{t,i}  (bias-free, unchanged)
```

After each training step:
```
for each expert i:
  if load_i > target_load:
    b_i -= γ   # make it less likely to be selected
  else:
    b_i += γ   # make it more likely to be selected
```

where `load_i` is the fraction of tokens routed to expert i in that step, `target_load = K / N`, and `γ = 0.001` in the paper.

This is a discrete-time proportional controller: the bias tracks the routing imbalance signal and damps it. Because the bias never enters the gating *weight* computation, the language-modeling gradient only sees the affinity scores — no auxiliary loss, no gradient interference.

A lightweight sequence-level auxiliary loss (coefficient α = 0.0001) is retained as a backstop to prevent extreme single-sequence imbalance, but it is 1000× smaller than the typical balancing-loss coefficient used in prior work.

### Multi-Token Prediction (MTP)

The main model produces a hidden state h_t for each position t. D MTP modules are stacked, each responsible for predicting token t+k (k = 1 … D). Module k contains:

1. **Linear projection**: merges the previous depth's output h_{t,k-1} with the embedding of token t+k-1
   ```
   combined_t = Linear([h_{t,k-1}; Embed(token_{t+k-1})])
   ```
2. **Transformer block**: a single full transformer block
   ```
   h_{t,k} = TransformerBlock(combined_t)
   ```
3. **Output head**: shared with the main model's vocabulary projection
   ```
   logits_{t,k} = Unembedding(h_{t,k})
   ```

Each depth k produces a standard cross-entropy loss L_k. The combined MTP loss added to the main loss is:

```
L_MTP = λ · (1/D) · Σ_{k=1}^{D} L_k
```

with λ = 0.1 and D = 1 in the released V3 model (the architecture supports D > 1).

**Causal chain property**: each depth's transformer block takes as input the previous depth's representation *plus* the embedding of the actual next token (teacher-forcing). This keeps the problem causal: depth k is predicting token t+k given all tokens up to t+k-1. No depth "cheats" by seeing its own target.

**At inference (speculative decoding)**:

```
# Single inference step producing K speculative tokens:
h_0 = main_model.forward(context)       # normal forward pass
draft_1 = MTP_module_1.forward(h_0, embed(predicted_token_0))
draft_2 = MTP_module_2.forward(draft_1, embed(draft_1_token))
# ... D drafts total

# Main model verifies all D in one forward pass
# (same rejection-sampling mechanism as standard speculative decoding)
```

Since the MTP modules share the main model's embedding and output head, the extra parameters per depth are only one transformer block (~3B parameters for a 671B model).

### FP8 mixed-precision training

Previous attempts at FP8 training used per-tensor scaling (one scale factor per weight matrix). V3 uses **per-tile (fine-grained) scaling**: a 128-element slice of a row or column gets its own quantization scale factor. This prevents one very-large value in the tensor from forcing the scale so high that all small values underflow.

Key design choices:
- **FP8 for**: GEMM operands (activations and weights in both forward and backward passes)
- **Higher precision for**: parameter updates (BF16/FP32 master copy), loss scaling, attention softmax, normalization layers
- **Accumulation**: 128-element partial dot products accumulated in FP32 before converting back to BF16/FP8 — this bounds the rounding error per accumulation step

The result: 2.788M H800 GPU hours for the full training run (14.8T tokens), estimated equivalent to ~$5.5M at H800 market rates, roughly one-tenth the cost estimates for comparable-capability closed-source models.

### DualPipe: pipeline parallelism for MoE

V3 uses expert parallelism (EP): each GPU holds a subset of the experts, and routing sends tokens across GPUs via all-to-all communication. The standard approach for pipeline + expert parallelism stalls the pipeline while waiting for all-to-all.

DualPipe's key idea: **interleave the forward pass of micro-batch k+1 with the backward pass of micro-batch k** in a way that the all-to-all communication of one pass is hidden behind the computation of the other pass. This is essentially double-buffering applied to the communication/compute overlap in pipeline parallelism, exploiting the asymmetry that compute (GEMM on tensor cores) and communication (NVLink/InfiniBand) use different hardware resources and can run concurrently.

Compared to 1F1B: DualPipe reduces pipeline bubble ratio from (p-1)/p to roughly 1/(2p), where p is the number of pipeline stages.

## Where it breaks

**Bias stability**: the γ update rule assumes roughly stationary load statistics across steps. During early training when representations are rapidly changing, the bias lags behind, potentially causing transient imbalance. The 1/1000th sequence-level auxiliary loss backstop addresses this, but the right γ is task-sensitive.

**MTP benefit is task-dependent**: MTP's training benefit comes from predicting the same token from multiple future positions. For highly unpredictable outputs (creative writing, diverse sampling), the auxiliary heads cannot predict far ahead and add little training signal. The ablations show ~0.4–0.5% perplexity improvement on code/math (more predictable) versus a smaller gain on prose.

**D=1 in practice**: the paper evaluates D=2 and D=3 MTP depths but ships D=1. Each additional depth adds ~0.5% training throughput overhead due to the extra backward pass. The speculative decoding benefit also diminishes because the second-depth acceptance rate depends on the first-depth acceptance rate being high.

**FP8 hardware lock-in**: the fine-grained tile quantization relies on hardware-level FP8 matrix multiply (H100/H800 Transformer Engine). Replicating this training on older hardware requires approximating the quantization, which the authors show matters: coarser quantization degrades perplexity measurably.

**Expert routing is still discrete top-K**: the bias term makes routing *statistically* balanced across a training step but cannot guarantee balance within a *single* forward pass. Expert load can still spike on pathological inputs (e.g., one sequence where all tokens route to the same expert).

## Why it works

**Auxiliary-loss-free balancing is a proportional controller**. The update rule `b_i += γ · (target_load - load_i)` is exactly the proportional (P) term of a PID controller, where the error signal is load imbalance. Control theory tells us: a P controller will stabilize around the setpoint as long as the gain γ is small enough relative to the system's time constant. Here the "system" is the routing distribution, which changes slowly during training, so a small γ is sufficient. The deeper principle: *any soft engineering constraint on a gradient-based system can be enforced via a state-based controller rather than via auxiliary loss, and the controller updates are outside the gradient tape.*

This generalizes: the same pattern appears in adaptive learning rates (Adam's m/v estimates are online controllers for gradient scale), curriculum learning schedulers, and self-paced learning. Whenever you want a behavior without baking it into the loss, consider: can a proportional integrator achieve the same thing?

**MTP is Futamura's first projection applied to speculative decoding**. Futamura's projection says: a program specialized on its first argument is equivalent to compiling it. MTP says: if during training you specialize the model to predict token t+k given the context *plus* the intermediate states it computed on the way to predicting t, you get a "compiled" version of the first k prediction steps that you can run at inference without re-doing the full forward pass. The connection to Copy-and-Patch JIT (this archive) and speculative decoding is exact: all three exploit the asymmetry between *offline specialization* (training time, cheap per-deployed-call) and *online execution* (inference time, expensive per-call).

**FP8 tile quantization is block floating-point, rediscovered**. Per-tile max-based quantization is structurally identical to block floating-point from the 1960s: group N numbers, extract one shared exponent for the group, store the mantissas. The novelty is applying it at the tile granularity that matches how modern GPU tensor cores process data, so the quantization aligns with the computation granularity. This is the same principle as BLAS blocking: match your data layout to your hardware's natural unit.

**The combined lesson**: V3 shows that the right place to solve inference-serving problems (load balance, latency) is often the *training objective*, not the serving stack. Training is cheap per token-served; inference is expensive per token-served. Any capability you can grow during training pays compound interest over the deployment lifetime.

## Going deeper

1. **EAGLE-2: Faster Inference of Language Models with Dynamic Draft Trees** (Li et al., 2024): the state-of-the-art approach to training dedicated speculative decoding draft heads, against which V3's MTP heads are a simpler drop-in. EAGLE-2 uses a tree search rather than a fixed chain, achieving higher acceptance rates. Reading EAGLE-2 alongside V3's MTP clarifies the design tradeoff between simplicity and acceptance rate.

2. **Loss-Free Balancing of Expert Routing in Mixture-of-Experts Models** (arXiv 2408.15664): the standalone paper from DeepSeek that introduced the auxiliary-loss-free balancing strategy. Contains the ablations and theoretical justification that the V3 technical report cites but doesn't reproduce in full.

3. **Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism** (this archive, 2026-06-24): the foundational reference for tensor and pipeline parallelism. DualPipe is best understood as an extension of the 1F1B schedule described there, specialized for the communication patterns of expert parallelism.
