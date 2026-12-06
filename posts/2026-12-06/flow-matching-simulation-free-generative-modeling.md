---
title: "Flow Matching Guide and Code"
source: https://arxiv.org/abs/2412.06264
author: Yaron Lipman, Marton Havasi, Peter Holderrieth, Neta Shaul, Matt Le, Brian Karrer, Ricky T. Q. Chen, David Lopez-Paz, Heli Ben-Hamu, Itai Gat
company: Meta FAIR / MIT CSAIL / Weizmann Institute
date_posted: 2024-12-09
date_digested: 2026-12-06
---

# Flow Matching Guide and Code

## What's new to learn

1. **Conditional Flow Matching (CFM)**: A technique that makes training a continuous normalizing flow as cheap as training a diffusion model — by regressing against *per-sample conditional* vector fields instead of the intractable marginal one. The gradient of the conditional objective equals the gradient of the marginal objective, so the simpler target is a free lunch.

2. **Probability paths are a design choice**: Any monotone interpolation from a noise distribution to the data distribution defines a valid generative model. Straight-line (OT) paths are kinetic-energy-optimal by Brenier's theorem and are demonstrably easier to learn than the curved paths induced by diffusion's VP-SDE.

3. **The continuity equation as the master constraint**: Any vector field u_t that satisfies ∂p_t/∂t + ∇·(u_t p_t) = 0 generates a valid flow. This single PDE from fluid mechanics unifies diffusion models, normalizing flows, optimal transport, and score-based generation under one framework.

## Prerequisites

- **Continuous Normalizing Flows (CNFs)**: the idea of transforming a distribution by integrating dx/dt = v_θ(t, x) forward in time. Know that CNFs exist; you do not need to know why training them was hard.
- **Gaussian noise as a source distribution**: the standard choice p₀ = N(0, I) as a tractable starting point.
- **Score matching and DDPM/DDIM**: understand that diffusion models predict noise or score, and that inference involves iterating T denoising steps. You need this only to appreciate the contrast; the deep dive does not assume you know the VP-SDE formalism.
- **Change of variables / Jacobian**: at a high level, why computing log-likelihood in a flow model requires a Jacobian trace, and why that's expensive.

## The core idea

**The problem with vanilla CNFs**

A continuous normalizing flow defines a generative model as an ODE:

```
dx/dt = v_θ(t, x),   t ∈ [0, 1]
x(0) ~ p₀ = N(0, I)
```

If you integrate this ODE from t=0 to t=1, x(1) should look like a sample from the data distribution p_data. The natural training objective is to minimize the KL divergence between the generated distribution and p_data, which requires computing log-likelihoods via the instantaneous change-of-variables formula — and that formula requires the trace of the Jacobian ∂v_θ/∂x at every time step during training. Computing an exact Jacobian trace costs O(d²) for a d-dimensional x. Stochastic estimators exist but are noisy and slow. For images at d=256×256×3 ≈ 200K, this is completely impractical.

**Flow Matching avoids ODE simulation entirely**

Instead of maximizing log-likelihood, Flow Matching directly regresses the neural network against a *target vector field*:

```
L_FM(θ) = E_{t ~ U(0,1), x ~ p_t(x)} [ ||v_θ(t, x) - u_t(x)||² ]
```

Here u_t is the vector field that generates a desired probability path p_t (from p₀=noise at t=0 to p_data at t=1). No ODE integration during training — just a simple MSE loss on vector fields.

**But there is a catch**: the marginal vector field u_t(x) is intractable. Computing it requires knowing p_t(x), the marginal over all data points, which is exactly the distribution we're trying to model.

**Conditional Flow Matching breaks the deadlock**

For each individual data point x₁ ~ p_data, we can design a *conditional* probability path p_t(x | x₁) — the distribution of "where x would be at time t if it ends at x₁." If we choose a simple path (say, Gaussian interpolation), the conditional vector field u_t(x | x₁) is known in closed form.

The Conditional Flow Matching loss is:

```
L_CFM(θ) = E_{t, x₁ ~ p_data, x_t ~ p_t(·|x₁)} [ ||v_θ(t, x_t) - u_t(x_t | x₁)||² ]
```

**Key theorem**: ∇_θ L_FM(θ) = ∇_θ L_CFM(θ).

The gradients are identical. Proof sketch: p_t(x) = ∫ p_t(x|x₁) p_data(x₁) dx₁, and because L² regression decomposes additively over marginalisation, the optimal v_θ for the marginal objective is E[u_t(x_t | x₁) | x_t], which is exactly the target the CFM objective regression converges to. The conditional loss is a free variance-reduction decomposition of the marginal loss.

**Practical consequence**: Training is now "sample t, sample a data point x₁, sample a noisy interpolation x_t, compute the conditional velocity, backprop." The same batch structure as DDPM, but targeting a velocity instead of a noise residual. No ODE integration during training ever.

## Mechanics

### Step 1: Choose a conditional probability path

The simplest and most popular design is **linear interpolation** (also called Optimal Transport CFM or Rectified Flow):

```
x_t = (1 - t) x₀  +  t x₁
```

where x₀ ~ N(0, I) and x₁ ~ p_data. This is a straight line from noise to data.

The conditional path is Gaussian:
```
p_t(x | x₁) = N(x ;  t x₁,  (1-t)² I)
```
(for σ_min → 0, which is the idealized OT limit)

The conditional vector field is the time derivative of the path:
```
u_t(x_t | x₀, x₁) = dx_t/dt = x₁ - x₀
```

This is **constant along the path** — the "velocity" does not change as t progresses. This is a strikingly simple target function.

Since x_t = (1-t)x₀ + t x₁ and we sample x₀ fresh for each training step, we can equivalently re-express as:
```
u_t(x_t | x₁) = (x₁ - x_t) / (1 - t)      [pointing from x_t toward x₁]
```

### Step 2: Training algorithm

```python
for each minibatch:
    x₁ = sample from dataset                     # data
    x₀ = torch.randn_like(x₁)                    # noise
    t  = torch.rand(batch_size, 1, 1, 1)          # time ∈ (0, 1)
    
    x_t = (1 - t) * x₀  +  t * x₁               # linear interpolation
    u_t = x₁ - x₀                                # target velocity (constant on path)
    
    v   = model(x_t, t)                          # predicted velocity
    loss = (v - u_t).pow(2).mean()               # MSE
    loss.backward(); optimizer.step()
```

That's the entire training loop for a state-of-the-art generative model. No noise schedule, no score network, no variance-preserving SDE.

### Step 3: Inference

Starting from x₀ ~ N(0, I), integrate the learned ODE forward:

```python
x = torch.randn(n_samples, C, H, W)
for t in torch.linspace(0, 1, num_steps):
    dt = 1 / num_steps
    v  = model(x, t)
    x  = x + v * dt                              # Euler step
```

Because paths are approximately straight lines, 10–50 Euler steps often suffice, compared to 100–1000 for DDPM. DEIS or Heun's method can further reduce NFEs to 4–8 with high quality.

### Why paths matter: curved vs. straight

The VP-SDE used in DDPM also has a corresponding **probability flow ODE** (the deterministic ODE that generates the same marginal distributions). Its vector field is:

```
u_t^{VP}(x) = f(t)x + (g(t)²/2) ∇log p_t(x)
```

This IS a flow matching vector field, but with curved paths. The curvature comes from the VP-SDE drift term f(t)x. A model solving this problem must track the changing curvature, requiring more function evaluations. OT paths straighten this out: by design, x_t already lives on the geodesic from noise to data, so the model's job degenerates to "point toward the destination."

### Architecture

Flow matching uses the same architectures as diffusion models (time-conditioned UNets, DiTs). The only difference is the training target: **velocity** (Δx per unit time) instead of noise (the error term in DDPM's denoising objective). These are related by a linear transformation at each (t, x_t), so pretrained diffusion models can be converted with relatively little retraining.

## Where it breaks

**Path crossings for multi-modal distributions**: OT-CFM paths are straight lines in expectation, but conditional on x₁, different data points x₁, x₁' have overlapping paths at intermediate t. If two paths from different modes cross, the model must learn to "choose" directions at the crossing point using context. For highly multimodal data (e.g., class-conditional generation with very different classes), training becomes harder. Consistency models and flow matching with better noise coupling (using an OT solver to pair x₀ and x₁ globally) partially address this.

**Discrete data**: Flow matching requires continuous state spaces for the ODE to be well-defined. For discrete tokens (text, molecular graphs), you need Discrete Flow Matching, which replaces the ODE with a CTMC (continuous-time Markov chain) over a discrete state space. This is an active research area and significantly more complex.

**Base distribution matters**: Using N(0,I) as the source means the model must "spread" samples from a unimodal Gaussian into a potentially highly structured data manifold. For structured inputs (graphs, proteins), better-designed base distributions (e.g., aligned noise, covariate-conditioned) substantially improve results.

**ODE solver stiffness**: The learned vector field can still be stiff near t=1 (close to data), requiring small step sizes. Adaptive ODE solvers help but add per-step cost. The tradeoff between path design and solver cost is an active research problem.

## Why it works

**The deeper principle**: Flow Matching, Diffusion Models, Normalizing Flows, and Score Matching are all instances of the same two-step recipe:

1. Define a probability path p_t from a tractable source (p₀) to the data distribution (p₁)
2. Train a parameterized field (velocity, score, or noise) to implement that path

The choice of path geometry determines how hard step 2 is and how many integration steps inference needs. This is a **continuous-time optimal control** problem — find the simplest field (least model capacity, fewest inference NFEs) that implements the desired marginal evolution.

**The continuity equation as a unifying PDE**: Any probability path p_t must satisfy:
```
∂p_t/∂t  +  ∇ · (u_t p_t) = 0
```
This is just the law of conservation of probability mass — it's the same PDE governing incompressible fluid flow in continuum mechanics. The score (∇log p_t) is related to u_t by the Fokker-Planck equation when you add diffusion. Score matching and flow matching both train a field to satisfy this equation; they differ only in which field they parameterize and which path they choose.

**Conditional Flow Matching is Rao-Blackwellization**: The standard statistical technique of reducing variance by conditioning on a sufficient statistic. The marginal vector field u_t(x) = E[u_t(x|x₁) | x_t]. Regressing against the conditional instead of the marginal is exactly Rao-Blackwell's theorem: the conditional estimator has lower variance, same bias. The "trick" that makes CFM practical is the same "trick" that makes DDPM's denoising score matching tractable.

**Straight lines are kinetic-energy-optimal**: By Brenier's theorem in optimal transport, the minimum-kinetic-energy transport plan between two distributions is deterministic and corresponds to straight-line displacement maps (when using L2 cost). OT-CFM paths are the **geodesics** of the Wasserstein-2 metric between distributions. This means a model trained on OT paths is implicitly finding the most economical way to reshape noise into data.

**The unification**:
- DDPM = flow matching on VP-SDE curved paths, parameterized via noise prediction
- DDIM = deterministic sampling of DDPM = ODE integration of that curved vector field
- Rectified Flow / OT-CFM = flow matching on straight-line (OT) paths
- Stochastic Interpolants = flow matching with arbitrary stochastic paths + SDE option
- Classical CNFs = flow matching but trained by maximizing log-likelihood (ODE simulation during training) rather than by regression

## Going deeper

1. **Original flow matching paper**: Lipman et al. (2022), "Flow Matching for Generative Modeling," ICLR 2023 — the first paper to propose the conditional FM trick. arXiv:2210.02747.

2. **Rectified Flow**: Liu et al. (2022), "Flow Straight and Fast: Learning to Generate and Transfer Data with Rectified Flow" — derives the same OT-CFM formulation independently. arXiv:2209.03003.

3. **MIT 6.S184 course notes**: Holderrieth & Erives (2025), "An Introduction to Flow Matching and Diffusion Models" — the most self-contained pedagogical derivation available, covering both the ODE and SDE perspectives, with a minimal code implementation. arXiv:2506.02070.
