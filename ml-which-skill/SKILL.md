---
name: ml-which-skill
description: |
  Given the user's current ML engineering situation, recommend which ML or FiftyOne skill
  to invoke next. Inspects the working directory state (recent commits, training runs,
  in-flight plans, recent docs) plus what the user says about where they are. Returns a
  ranked recommendation with one-line "why" for each. Use when stuck, when finishing a
  step and wondering what's next, or when there are multiple options and you want to pick
  rationally. Use when asked to "what skill should I use", "what's next", "I'm stuck",
  "recommend a skill", or "what ML skill fits this".
allowed-tools:
  - Read
  - Bash
  - Grep
  - Glob
  - AskUserQuestion
---

# /ml-which-skill

Recommend the right skill for the user's current ML engineering situation.

## Procedure

### 1. Read the situation
Combine two sources:

**A. User-provided context.** What the user typed in their request. If they didn't describe their situation, ask once:
> "What's the situation? (e.g. 'just finished training, results look weird'; 'about to start a new component'; 'design phase for X'; 'training diverged at step 5k')"

**B. Repo signals** — inspect quickly without deep reading:
- `git log -10 --oneline` — what's recently shipped
- `ls docs/runs/` (newest first) — recent training runs and their state
- `ls docs/plans/` — in-flight plans
- `ls docs/ideation/` — recent ideation
- `ls docs/experiments/` — recent experiment artifacts
- Any `pose_model/checkpoints/*.pt` — trained models present
- Any `cause-of-death.md` files — recent training failures

### 2. Map situation → skills
Use this decision table. Pick the top match; mention 1–2 runners-up.

| Situation | Primary | Why |
|---|---|---|
| Starting a new component, don't know the standard approach | `/ml-standard-practices` | Find how others have solved it |
| Designing math for a new component | `/ml-advanced-math` | Adjacent-field primitives ranked for fit |
| Have multiple architectures, don't know which | `/ml-ablate-arch` | LR range test + K-step proxy |
| Architecture locked, need to pick HPs | `/ml-tune-hp` | Hydra + Optuna sweep |
| Training code written, want to make sure no free wins missing | `/ml-tricks` | Standard tricks audit |
| About to launch a long training run | `/ml-train` (wrapped in `/ml-reproduce`) | Active monitoring + provenance |
| Training run completed, results look weird | `/ml-validate-images` | Failure cluster discovery |
| Just shipped, want a documented record | `/ml-reproduce` | ARA experiment artifact |
| Have a working teacher, want a smaller student | `/ml-distill` | Knowledge distillation |
| Model trained, ready for browser/CPU deploy | `/ml-quantize-export` | Quantize + ONNX parity |
| New dataset acquired, before training on it | `/ml-dataset-curate` | Audit + dedup + splits |
| Image data exploration / model evaluation | `fiftyone-model-evaluation` | TP/FP/FN slicing, mAP |
| Find similar / duplicate images | `fiftyone-find-duplicates` | Brain similarity dedup |
| Visualize failure clusters in embedding space | `fiftyone-embeddings-visualization` | UMAP + cluster discovery |
| Need to inspect dataset schema | `fiftyone-dataset-curation` | End-to-end curation |
| Run a model on dataset | `fiftyone-dataset-inference` | Inference with Zoo/custom models |
| Import a new dataset format | `fiftyone-dataset-import` | Auto-detect format |
| Build a notebook walkthrough | `fiftyone-create-notebook` | Tutorial / how-to notebook |

### 3. Cross-check against ordering
The natural sequence is:
```
practices/math → dataset → ablate → tricks → tune → train+reproduce → validate → distill → quantize
```
If the user is recommending something out of order (e.g. tuning before ablating), surface that.

### 4. Output
- **Top recommendation** with one-line "why"
- **Runner-up(s)** if borderline
- **What to do AFTER** that skill completes — the natural next step in the chain
- **If nothing fits**: say so honestly. Don't force a skill. Suggest `/compound-engineering:ce-brainstorm` or just plain conversation.

## Anti-patterns
- Recommending a skill the user just ran (read recent docs/runs to avoid)
- Skipping the situation-capture step and just dumping the table
- Recommending more than 3 skills — pick one primary
- Hiding ordering violations to avoid friction
