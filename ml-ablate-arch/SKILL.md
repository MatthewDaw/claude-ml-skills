---
name: ml-ablate-arch
description: |
  Run architecture ablation experiments to choose between candidate designs. Uses
  LR range test (Smith 2018) + K-step proxy metric comparison — NOT "overfit one batch",
  which is a pipeline sanity check, not an architecture selector (per Karpathy 2019 recipe;
  selecting by overfitting speed wrongly biases toward over-parameterization, which is
  exactly wrong for CPU inference targets). Returns a ranked comparison with confidence
  interval and a recommended choice. Use when deciding between architectural variants —
  backbone, head, normalization, activation, depth, width. Use when asked to "ablate",
  "compare architectures", "which backbone", or "which head".
allowed-tools:
  - Read
  - Edit
  - Write
  - Bash
  - Agent
  - AskUserQuestion
---

# /ml-ablate-arch

Compare candidate architectures via LR range test + K-step proxy. Replaces the common "overfit a small batch and pick whichever overfits fastest" heuristic — which is a pipeline-bug detector (Karpathy 2019), not an architecture selector.

## Why not "overfit best"?
- Overfitting speed measures **capacity**, not **generalization efficiency**
- For small datasets or CPU inference targets, you want generalization efficiency
- Overfit-best selects for over-parameterized heads — exactly wrong for in-browser CPU deployment
- See: karpathy.github.io/2019/04/25/recipe/ ; arxiv 2510.18245 (small-scale ablation methodology)

## Procedure

### 1. Define the comparison
Ask (or extract from context):
- **Ablation axis**: e.g. "backbone: ResNet18 vs MobileNetV3 vs custom"; "head: SimCC vs heatmap"
- **Val metric**: e.g. "2D PCK", "top-1 accuracy", "val loss"
- **Training budget**: default K = 10% of full budget; user can override

### 2. Per-variant LR range test (Smith 2018)
For each variant:
- Sweep LR from 1e-6 to 1e-1 in ~100 steps on a small data subset
- Record max val-metric reached
- ~5 min/variant on g4dn
- Use the variant's best LR for step 3

### 3. K-step training per variant
- Train for K steps at the LR from step 2, cosine annealing
- Log val metric every M = K/20 steps
- Use the existing training entrypoint (`train_detector.py` / `train_classifier.py`); add `--max-steps K`

### 4. Rank + confidence interval
- Rank by val-metric-at-K
- Run 3-seed reruns of the top 2 candidates to get CI
- Overlay val curves; save plot to `docs/ablations/<YYYY-MM-DD>-<axis>.png`

### 5. Report
Write `docs/ablations/<YYYY-MM-DD>-<axis>.md`:
- Ablation axis + variants
- Per-variant LR range test results (best LR, max val-metric)
- K-step val curves with CI for top 2
- **Recommendation**: which to pick, why, with confidence
- Compute cost spent (sum of GPU-hours)

## Repo integration
- Stage-1: `pose_model/src/pose_model/train_detector.py` accepts `--backbone` and `--head`
- Stage-2: `pose_model/src/pose_model/train_classifier.py` similarly
- Use `--smoke` mode to validate config, then `--max-steps K` for real run
- MLflow experiment name: `ablate-<axis>`

## Pushback you'll receive
If a user insists on overfit-to-find-best, ask:
- **Verifying gradients flow** (pipeline sanity)? → yes, then overfit-one-batch is correct (just one batch, one variant)
- **Picking an architecture** for a long training run? → no, use this skill
- **Final compute-matched shootout**? → use Chinchilla-style same-FLOPs comparison instead

## Don't
- Pick a winner from a single seed — always validate top 2 with 3-seed reruns
- Compare variants with different LRs not from a range test (LR is a confound)
- Skip the LR range test "to save time" — it IS the time-saver (avoids picking a variant that just needed a different LR)
