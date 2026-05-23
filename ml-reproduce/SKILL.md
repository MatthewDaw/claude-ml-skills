---
name: ml-reproduce
description: |
  Wrap a training or eval run in a structured experiment record with full provenance — git
  SHA, exact CLI, config snapshot, data manifest hash, env (uv lock SHA, GPU, CUDA), results,
  decisions made and why. Implements the ARA (Agent-Native Research Artifact) pattern from
  zechenzhangAGI/AI-research-SKILLs: Compiler (capture-at-launch) + Research Manager (capture-
  during-run) + Rigor Reviewer (capture-after). Use to make every experiment reproducible and
  to surface decision rationale months later. Use when asked to "wrap this experiment",
  "record the run", "experiment artifact", or "make it reproducible".
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - AskUserQuestion
---

# /ml-reproduce

Wrap an experiment in a reproducibility artifact (ARA pattern).

## The artifact
Each experiment lives under `docs/experiments/<YYYY-MM-DD>-<slug>/`:
- `manifest.yaml` — git SHA, command, config, data manifest hash, env (uv lock SHA, GPU, CUDA, Python)
- `decisions.md` — choices made + rationale (every override of a default needs one line)
- `results.md` — final metrics + ablations + comparison to prior baseline
- `rigor-review.md` — self-review against the rigor checklist
- (optional) `figures/` — committed plots

## Phases

### Compiler (pre-launch)
Capture:
- `git rev-parse HEAD` + diff against `main`
- Exact CLI command
- Resolved Hydra/YAML config (post-override)
- Data manifest SHA (the npz/parquet manifest hash)
- `uv.lock` SHA + GPU info + CUDA version
Write `manifest.yaml`. If user is overriding any default, prompt: "why are you overriding X?" Capture in `decisions.md`.

### Research Manager (during run)
- Every ~30 min during long runs: one-line status to `decisions.md`
- If run is killed by `/ml-train`, append the cause-of-death

### Rigor Reviewer (post-run)
Self-review against:
- [ ] Baseline comparison present (vs current best, not just absolute)
- [ ] Confidence interval (≥3 seeds) for headline metric
- [ ] Ablations isolate the variable claimed
- [ ] No train/eval leak (check data manifest)
- [ ] Failure analysis done (`/ml-validate-images`)
- [ ] Decision rationale documented

For each ❌, write "would need to do X to fix." Don't claim a result is meaningful if ❌ remains on rows 1–4.

## Output
`results.md` is the canonical artifact. PR descriptions link to it. Future sessions read it cold.

## Anti-patterns
- Writing the artifact after-the-fact from memory
- Skipping rigor review on "small" experiments (they compound into wrong decisions)
- Editing `manifest.yaml` after the run (immutable by convention)
