---
name: ml-tricks
description: |
  Audit ML training code against a checklist of standard engineering tricks (LR warmup,
  cosine annealing, gradient clipping, mixed precision, dropout, EMA, label smoothing,
  weight decay, init, augmentation, AdamW bias decay, torch.compile, stochastic depth)
  and propose targeted PR-ready edits with rationale. Don't add tricks blindly — under-fit
  models should skip regularization tricks. Use after the model trains successfully but
  before launching expensive runs, to make sure no free wins are left. Use when asked to
  "audit training code", "add ML tricks", "best practices check", or "what am I missing".
allowed-tools:
  - Read
  - Edit
  - Write
  - Bash
  - Grep
---

# /ml-tricks

Read the training code and audit against the standard ML engineering tricks checklist. Propose targeted edits with rationale.

## The checklist (Karpathy recipe + 2025 vision practice)

| # | Trick | Default | When to skip |
|---|---|---|---|
| 1 | LR warmup (linear or cosine, 5% of training) | ON | Tiny models with <100 steps |
| 2 | Cosine annealing or 1-cycle LR | 1-cycle for vision | Staged training |
| 3 | Gradient clipping (norm=1.0) | ON | If grads are well-behaved (verify with hist) |
| 4 | Mixed precision (AMP, bf16 if available) | ON | If FP16-incompatible ops present |
| 5 | Dropout (0.1 in heads, 0.0 in backbones unless overfit) | Conditional | If under-fit, skip |
| 6 | Label smoothing (0.1 for CE classification) | ON for classification | Regression / NLL |
| 7 | EMA of model weights | ON for final eval | If wall-clock-bound |
| 8 | Weight decay (1e-4, decoupled AdamW) | ON | If using SGD with explicit L2 |
| 9 | Init: Kaiming for ReLU, Xavier for tanh, default for transformer | Verify | If pretrained init |
| 10 | Augmentation (per-domain) | ON | If data is already augmented upstream |
| 11 | Gradient accumulation | Conditional | If batch_size fits |
| 12 | Stochastic depth / DropPath in deep backbones | Conditional | <12 layers |
| 13 | Bias + norm decay disabled in AdamW (weight_decay=0 for bias/norm params) | ON | Rarely skip |
| 14 | `torch.compile` (PyTorch 2.x) | ON if stable | If dynamic shapes or debug |
| 15 | Channels-last memory format for conv backbones | ON if conv | If transformer |
| 16 | Fused optimizer kernels (AdamW fused) | ON | If using a custom optimizer |

## Procedure

### 1. Find the training entrypoint
Default: most-recently-modified `train_*.py` in `pose_model/`. If multiple candidates, ask.

### 2. Audit
Read the file + optimizer / scheduler / loss / dataloader setup. For each checklist item, classify:
- ✅ Present and correct
- ⚠️ Present but mis-configured (e.g. warmup too short, dropout too aggressive)
- ❌ Missing
- N/A with one-line reason

### 3. Diagnose first, then propose
Before proposing tricks, check the model regime:
- **Under-fit** (val loss not falling) → propose capacity/LR/data tricks; do NOT propose dropout, label smoothing, weight decay, augmentation. Adding regularization to an under-fit model makes it worse.
- **Over-fit** (val loss rising while train loss falls) → propose regularization tricks
- **Trained well** → propose squeezing-tricks (EMA, compile, mixed precision)

### 4. Propose edits
For each ❌ or ⚠️ that applies to the current regime, write a targeted edit:
- File + line number
- Before/after snippet
- One-sentence rationale citing the trick number
- Estimated impact: high / medium / low

### 5. Report
Write `docs/audits/<YYYY-MM-DD>-<entrypoint>-tricks.md`:
- Checklist as a table (✅/⚠️/❌/N/A per row)
- Regime diagnosis (under/over/well-fit)
- Proposed edits in priority order (high-impact first)
- Offer to apply the top 3 edits in a follow-up; don't bulk-apply 14 at once

## Don't
- Don't propose tricks that don't apply (label smoothing on regression)
- Don't add multiple regularizers at once — propose one, validate, iterate
- Don't disable existing tricks without checking why they were added (read git blame)
