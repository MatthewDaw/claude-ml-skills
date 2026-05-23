---
name: ml-tune-hp
description: |
  Run hyperparameter search via Optuna integrated with Hydra configs and MLflow tracking.
  TPE / CMA-ES sweeps — the modern solo-researcher consensus (Optuna is free, offline,
  EC2-compatible; W&B Sweeps unnecessary solo). Returns top-K configs with their val
  metrics and a parameter-importance plot. Use after architecture is locked (see
  /ml-ablate-arch) and you want to optimize learning rate, weight decay, dropout,
  augmentation strength, etc. Use when asked to "tune hyperparameters", "sweep", "search
  HPs", or "find best LR".
allowed-tools:
  - Read
  - Edit
  - Write
  - Bash
  - Agent
  - AskUserQuestion
---

# /ml-tune-hp

Hyperparameter search via **Hydra + Optuna + MLflow** — the modern solo-EC2 stack.

## One-time setup (idempotent — check before adding)
Confirm `pose_model/pyproject.toml` has:
- `hydra-core>=1.3`
- `hydra-optuna-sweeper>=1.2`
- `optuna>=3.5`
- `mlflow` (already present per repo)

If the training entrypoint isn't Hydra-driven yet, wrap the existing CLI in a thin `train_hydra.py` that maps Hydra config keys to the existing argparse interface — don't rewrite the trainer.

## Procedure

### 1. Define the search
Ask:
- **Target script** (default: most-recently-modified `train_*.py`)
- **Parameters + ranges** (e.g. `lr: log(1e-5, 1e-2)`, `weight_decay: log(1e-6, 1e-2)`, `dropout: uniform(0.0, 0.5)`)
- **Objective metric** + direction (e.g. `val/pck_2d`, maximize)
- **Budget**: N trials (default 50), max wall-clock (default 6h)

### 2. Write sweep config
Create `pose_model/conf/sweep/<YYYY-MM-DD>-<topic>.yaml`:
```yaml
defaults:
  - override hydra/sweeper: optuna
hydra:
  sweeper:
    direction: maximize
    n_trials: 50
    sampler:
      _target_: optuna.samplers.TPESampler
    params:
      train.lr: tag(log, interval(1e-5, 1e-2))
      train.weight_decay: tag(log, interval(1e-6, 1e-2))
      train.dropout: interval(0.0, 0.5)
```

### 3. Launch
- Smoke locally first (3 trials, 100 steps each) to validate config
- Full sweep on EC2:
  ```bash
  uv run python pose_model/train_hydra.py --multirun --config-name sweep/<YYYY-MM-DD>-<topic>
  ```
- Stream Optuna study to MLflow (one run per trial)
- Each trial is `/ml-train`-supervised (early-exit on divergence saves trial budget)

### 4. Report
Write `docs/sweeps/<YYYY-MM-DD>-<topic>.md`:
- Top-5 configs with val metric
- Optuna parameter-importance plot (`optuna.importance.get_param_importances`)
- Anomalies surfaced:
  - Any parameter that hit the boundary (range too narrow → widen and re-sweep)
  - Any trial killed early by `/ml-train` (and why)

## Anti-patterns
- Grid search over more than 2 parameters → use TPE
- Sweeping >5 parameters at once without strong priors → narrow to top-3 first
- Sweeping before architecture is locked → run `/ml-ablate-arch` first
- Sweeping with too few trials per parameter (rule of thumb: ≥10 trials per parameter)
