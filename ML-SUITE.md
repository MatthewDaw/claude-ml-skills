# ML engineering skills suite

User-global Claude skills for the ML engineering inner loop. Designed for this user's stack:
PyTorch + uv + EC2 g4dn for training + Mac for dev + MLflow tracking + in-browser CPU inference target.

## The suite (12 skills)

| Skill | When to use |
|---|---|
| `/ml-which-skill` | Don't know which skill fits — meta-router |
| `/ml-standard-practices` | Starting a new component, want to know "how do similar people solve this" |
| `/ml-advanced-math` | Want experimental advanced math primitives from adjacent fields |
| `/ml-ablate-arch` | Choosing between architectural variants (LR range test + K-step proxy, NOT overfit-best) |
| `/ml-tricks` | Audit training code against standard ML eng tricks checklist |
| `/ml-tune-hp` | Hyperparameter search via Hydra + Optuna + MLflow (after architecture is locked) |
| `/ml-train` | Launch a full training run with active monitoring + early-exit on pathology |
| `/ml-validate-images` | After training, find visual failure cases and propose targeted fixes (FiftyOne-backed) |
| `/ml-reproduce` | Wrap every experiment in a structured reproducibility artifact (ARA pattern) |
| `/ml-distill` | Knowledge distillation (teacher → student) |
| `/ml-quantize-export` | Quantize + export to ONNX with parity validation against float reference |
| `/ml-dataset-curate` | Audit a new dataset (annotation quality, dupes, splits) before training mix |

## Typical workflow

```
new component
  └─ /ml-advanced-math   (or /ml-standard-practices)
     └─ ideation doc
        └─ pick survivors → plan doc
           └─ /ml-dataset-curate   (if new data)
              └─ /ml-ablate-arch
                 └─ /ml-tricks
                    └─ /ml-tune-hp
                       └─ /ml-train  (wrapped by /ml-reproduce)
                          └─ /ml-validate-images
                             └─ iterate on failures
                                └─ /ml-distill   (if compressing)
                                   └─ /ml-quantize-export   (for deploy)
```

When stuck or unsure, `/ml-which-skill` reads recent docs/runs + asks one question and recommends.

## Also installed: FiftyOne skills (Apache 2.0, voxel51/fiftyone-skills)

16 skills under `~/.claude/skills/fiftyone-*/`:
- `fiftyone-model-evaluation` — TP/FP/FN slicing, mAP, confusion matrix
- `fiftyone-embeddings-visualization` — UMAP failure clustering
- `fiftyone-dataset-curation` — end-to-end dataset inspection
- `fiftyone-find-duplicates` — brain-similarity dedup
- `fiftyone-dataset-inference` — run models on datasets
- `fiftyone-dataset-import` — auto-detect import (COCO, YOLO, VOC, KITTI, HF Hub)
- `fiftyone-dataset-export` — dataset export
- `fiftyone-create-notebook` — Jupyter walkthrough generator
- `fiftyone-zoo-remote-model` — register custom models in the Zoo
- `fiftyone-troubleshoot` — diagnose common FiftyOne issues
- `fiftyone-issue-triage` — triage GitHub issues
- `fiftyone-develop-plugin` — build custom plugins
- `fiftyone-eval-plugin` — audit plugins
- `fiftyone-generate-data-lens-connector` — external DB connector
- `fiftyone-voodo-design` — UI components
- `fiftyone-code-style` — FiftyOne coding conventions

## Conventions all skills follow

- Write artifacts under `docs/<category>/<YYYY-MM-DD>-<slug>.<ext>` so chronological scan works
- Log experiments to MLflow when applicable
- Surface conflicts with existing decisions in `docs/plans/` rather than silently overriding
- Push back on bad practices with citations (overfit-best for arch selection, grid search >2 params, distillation without baseline, etc.)
- Don't propose multiple changes at once when one will do
- Cite arxiv / paper IDs for technique-level claims

## Installed
- ML suite: 2026-05-23
- FiftyOne: 2026-05-23 from voxel51/fiftyone-skills@main
