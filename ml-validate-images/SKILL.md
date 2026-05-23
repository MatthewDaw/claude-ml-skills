---
name: ml-validate-images
description: |
  Visual failure analysis for vision models. Renders predictions vs ground truth, clusters
  failure modes (per class, per keypoint, per embedding cluster, per metadata correlate),
  and proposes ONE targeted fix per cluster. Wraps the installed FiftyOne skills
  (fiftyone-model-evaluation, fiftyone-embeddings-visualization, fiftyone-find-duplicates)
  with project-specific glue for this user's PoseDetection schema. Use after a training
  run completes to find what's failing and why. Use when asked to "find failures",
  "validate predictions", "render failure cases", or "what's broken with the model".
allowed-tools:
  - Read
  - Bash
  - Write
  - Edit
  - Skill
  - Agent
  - AskUserQuestion
---

# /ml-validate-images

Visual failure analysis for vision model output. Leverages installed FiftyOne skills + this project's PoseDetection schema.

## Prerequisites
- FiftyOne skills installed (`~/.claude/skills/fiftyone-*/`) — done as of 2026-05-23
- A trained checkpoint + eval split

## Procedure

### 1. Pick model + dataset
- Default model: most recent `pose_model/checkpoints/*.pt`
- Default dataset: held-out split from PopSign or InterHand2.6M (per training)
- Confirm with user if multiple options exist

### 2. Predict + materialize in FiftyOne
- Run inference on the eval set
- Build a FiftyOne dataset: one sample per image with:
  - `predictions` field (PoseDetection schema: 49-kp 2D/3D, per-keypoint `sigma_2d` if available, MANO params)
  - `ground_truth` field (same schema)
  - `metadata`: signer_id, sign_label, lighting/pose tags if available
- For Stage-1: render predicted keypoints + GT keypoints overlaid; per-keypoint Σ as ellipse if available
- For Stage-2: predicted sign label + GT + per-factor distances (d_hs, d_loc, d_or, d_mv) from the pose-delta harness if present

### 3. Invoke FiftyOne skills (chain via Skill tool)
- **`fiftyone-model-evaluation`** — TP/FP/FN slicing, confusion matrix, mAP / top-1
- **`fiftyone-embeddings-visualization`** — UMAP on backbone features or factor distances → failure clusters
- **`fiftyone-find-duplicates`** — only if leak between train/eval is suspected

### 4. Identify failure clusters
Group failures by:
- Predicted class (which classes are confused?)
- Per-keypoint error (which keypoints are worst?)
- Embedding cluster (visually similar failures?)
- Metadata correlate (lighting / pose / hand-shape / signer)

### 5. Propose ONE targeted fix per major cluster
- Augmentation gap → add specific augmentation (e.g. low-light synth)
- Loss imbalance → reweight per-class CE
- Head capacity → ablate larger head (chain to `/ml-ablate-arch`)
- Annotation quality → flag for re-labeling (chain to `fiftyone-issue-triage`)
- Architectural mismatch → propose a new ideation (chain to `/ml-advanced-math`)

### 6. Report
Write `docs/runs/<slug>/failure-analysis.md`:
- Top 3 failure clusters with representative example images saved to `docs/runs/<slug>/failures/`
- Proposed fix per cluster + expected impact
- Next action (usually one fix at a time)

## Anti-patterns
- Proposing fixes for clusters with < 5 examples (noise)
- Ship a "fix everything" PR — one fix at a time, validate, iterate
- Skip the embedding visualization step (failure cluster discovery is the load-bearing insight)
