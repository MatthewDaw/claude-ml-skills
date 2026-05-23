---
name: ml-distill
description: |
  Set up and run knowledge distillation: teacher (larger / slower) → student (smaller /
  faster / CPU-target). Handles loss formulation (soft targets + hard targets + feature
  matching), temperature scheduling, and distillation-specific monitoring. Builds on this
  project's `pose_model/src/pose_model/distill.py` + `distillation/` subdir. Use when you
  have a working teacher and want a deployable student, or for cross-stage distillation
  (Stage-1 → Stage-2 in this project's harness plan). Use when asked to "distill",
  "student model", "compress this model", or "teacher-student".
allowed-tools:
  - Read
  - Edit
  - Write
  - Bash
  - Skill
  - AskUserQuestion
---

# /ml-distill

Knowledge distillation. Reuse `pose_model/src/pose_model/distill.py` + `distillation/` modules — don't start from scratch.

## Modes
1. **Response distillation** (Hinton 2015) — student matches teacher softmax at temperature T (default T=4 classification)
2. **Feature distillation** (FitNets) — student matches teacher intermediates via a projection head
3. **Relational distillation** (RKD) — student matches pairwise distances/angles in teacher's feature space
4. **Cross-stage distillation** (this project) — Stage-1 keypoint outputs become soft targets for Stage-2; see harness plan §3

## Procedure

### 1. Capture setup
- Teacher checkpoint + student architecture
- Mode (default: response + feature)
- Temperature T (default 4 for classification, 1 for regression-ish)
- Loss weighting (default 0.5 hard + 0.5 soft)
- Data: teacher's train set, or new unlabeled?

### 2. Wire it
Read `pose_model/src/pose_model/distill.py` and the `distillation/` modules. Extend, don't rewrite. Distillation infra is easy to over-engineer.

### 3. Pre-flight
- Verify teacher hits expected accuracy on a held-out batch (gut-check)
- Floor baseline: student trained from scratch on hard targets only. Distillation must beat this; otherwise it's not helping.

### 4. Train
Chain to `/ml-train`. Monitor specifically:
- Soft-loss / hard-loss ratio (roughly balanced after T scaling)
- Student-vs-teacher accuracy gap (should narrow; if it widens, T is wrong)
- Feature matching loss (FitNets) — should decrease

### 5. Validate
- Final accuracy vs from-scratch baseline (must beat)
- Latency on deploy target (CPU/WebGPU) — the whole point
- If gap < 1%, ship; if larger, iterate on T and loss weights

## Anti-patterns
- Distilling before the teacher is fully trained
- T=1 (just CE) and calling it distillation
- Tuning T without watching loss ratio
- Skipping the from-scratch baseline
