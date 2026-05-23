---
name: ml-train
description: |
  Launch a full ML training run with active monitoring. Watches loss / gradient norm /
  spectral-alignment signals and kills the run on divergence (NaN, exploding loss,
  spectral collapse) before wasting EC2 compute. Reports cause-of-death and a recommended
  fix. Uses Spectral Alignment (arxiv 2510.04202) as an early divergence predictor and the
  NaN taxonomy from arxiv 2311.03938. Use when launching any training run longer than
  ~30 minutes. Use when asked to "train the model", "launch training", "kick off the run",
  or "start training on EC2".
allowed-tools:
  - Bash
  - Read
  - Edit
  - Write
  - Agent
  - AskUserQuestion
---

# /ml-train

Launch a real training run and supervise it. Exit early on pathology so EC2 compute isn't wasted.

## Kill thresholds

| Signal | Kill condition | Source |
|---|---|---|
| Loss NaN/Inf | Any single step | Standard |
| Loss > 10× initial after 1k steps | Diverging | Standard |
| Loss flat (Δ < 1%) over last 20% of training | Plateau | Standard |
| Gradient norm > 100 | Exploding gradients | Standard |
| Spectral Alignment collapse (sign-diversity loss > θ) | Predicts divergence hundreds of steps early | arxiv 2510.04202 |
| Val metric regression over K eval checkpoints | Overfit (only kill if K is large) | Standard early stopping |
| NaN taxonomy patterns (sqrt-loss near-zero target, log-sigmoid instability, variance impl bug) | Diagnostic + kill | arxiv 2311.03938 |

## Procedure

### 1. Pre-flight
- If `/ml-tricks` audit isn't recent (< 24h), surface that
- If `/ml-ablate-arch` hasn't been run for this architecture, flag
- Confirm `--smoke` run passes locally (1 batch, 5 steps, no NaN)
- Wrap launch via `/ml-reproduce` so the experiment is recorded

### 2. Launch
- Prefer `just ec2-train-<topic>` if recipe exists; else rsync + ssh + nohup
- Capture PID, log path, MLflow run ID
- Slug: `<YYYY-MM-DD>-<topic>`

### 3. Monitor
Parse log lines as they arrive:
- Track loss, grad norm, LR, val metrics by step
- Every K=500 steps: compute Spectral Alignment via a small probe (call user's checkpoint with a 1-batch SA computation)
- Every 1000 steps: write to `docs/runs/<slug>/progress.md`

### 4. Kill decision
If any threshold fires:
- SSH and `kill -SIGTERM <pid>`
- Capture last 200 log lines + checkpoint metadata
- Write `docs/runs/<slug>/cause-of-death.md`:
  - Which threshold fired + at what step
  - Last good step
  - Recommended fix: lower LR / add warmup / fix NaN source / reduce model size / etc.

### 5. Healthy completion
- Final eval, log to MLflow
- Write `docs/runs/<slug>/results.md` with curves + final metrics
- Hand off to `/ml-validate-images` for failure-case analysis

## Anti-patterns
- Launching without `--smoke` first
- Multiple long runs in parallel without separate MLflow experiments
- "Continue the diverged run to see if it recovers" — it won't
- Killing too aggressively on noisy val curves (use the K-checkpoint window, not single-step)
