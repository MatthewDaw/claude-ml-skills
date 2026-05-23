# claude-ml-skills

Custom Claude Code skills for ML engineering. Designed for a stack of
PyTorch + uv + EC2 g4dn (training) + Mac (dev) + MLflow tracking +
in-browser CPU inference target.

See [ML-SUITE.md](ML-SUITE.md) for the full skill index and the typical
workflow chart.

## Install on a new machine

```bash
git clone https://github.com/MatthewDaw/claude-ml-skills.git /tmp/claude-ml-skills
mkdir -p ~/.claude/skills
cp -r /tmp/claude-ml-skills/ml-* ~/.claude/skills/
cp /tmp/claude-ml-skills/ML-SUITE.md ~/.claude/skills/
```

Each `ml-*` directory is a single Claude Code skill (a `SKILL.md` file
plus optional supporting docs). Claude Code auto-discovers them from
`~/.claude/skills/`.

## Skills

| Skill | When to use |
|---|---|
| `/ml-which-skill` | Don't know which skill fits — meta-router |
| `/ml-standard-practices` | Starting a new component, want to know "how do similar people solve this" |
| `/ml-advanced-math` | Want experimental advanced math primitives from adjacent fields |
| `/ml-ablate-arch` | Choosing between architectural variants |
| `/ml-tricks` | Audit training code against standard ML eng tricks checklist |
| `/ml-tune-hp` | Hyperparameter search via Hydra + Optuna + MLflow |
| `/ml-train` | Launch a full training run with active monitoring + early-exit on pathology |
| `/ml-validate-images` | After training, find visual failure cases (FiftyOne-backed) |
| `/ml-reproduce` | Wrap every experiment in a structured reproducibility artifact |
| `/ml-distill` | Knowledge distillation (teacher → student) |
| `/ml-quantize-export` | Quantize + export to ONNX with parity validation |
| `/ml-dataset-curate` | Audit a new dataset before adding to training mix |
