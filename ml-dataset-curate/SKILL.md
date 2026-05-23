---
name: ml-dataset-curate
description: |
  Curate a newly acquired dataset: annotation quality audit, duplicate removal, class /
  signer distribution check, and stratified train/val/test split creation. Integrates with
  installed FiftyOne skills (fiftyone-dataset-curation, fiftyone-find-duplicates) for
  visualization and dedup. Use after acquiring a new dataset and before adding it to a
  training mix. Use when asked to "curate the dataset", "audit annotations", "dedup data",
  "make splits", or "prep this dataset for training".
allowed-tools:
  - Read
  - Write
  - Bash
  - Skill
  - Agent
  - AskUserQuestion
---

# /ml-dataset-curate

Curate a dataset before training on it. For this project, supports the ~20GB new-data acquisition described in `docs/ideation/2026-05-21-detector-dataset-selection-ideation.md`.

## Procedure

### 1. Capture context
Ask (or extract):
- Dataset path + format (parquet / npz / image dir / video)
- Intended use: Stage-1 detector training / Stage-2 classifier training / eval-only
- Stratification axis: signer-aware? class-balanced? domain-balanced?

### 2. Annotation audit
Per annotation field, compute:
- % missing
- % out-of-range
- % suspicious (zero-keypoint frames, all-NaN clips, single-frame clips for Stage-2)

Sample 50 random items; render visually if image data. Write findings to `docs/datasets/<YYYY-MM-DD>-<name>-audit.md`.

### 3. Dedup
- **Image data**: perceptual hash (pHash) or FiftyOne brain similarity (chain to `fiftyone-find-duplicates`)
- **Pose data**: hash on canonical keypoint vector after rounding
- **Within-dataset dupes**: default remove
- **Cross-dataset dupes** (vs existing training mix): default keep only in newer dataset

### 4. Class / signer distribution
- Histogram of class labels
- Histogram of signer IDs (for ASL data)
- Flag classes with < 10 samples (too few for closed-set classification)
- Flag signers with < 3 clips (too few for stratified split)

### 5. Splits
- Default: 80/10/10 train/val/test
- **NEVER put the same signer in both train and val/test for ASL data** — signer leak inflates val accuracy
- Seed: 42, recorded
- Write `splits/train.txt`, `splits/val.txt`, `splits/test.txt` next to the dataset
- Write `manifest.yaml` with split sizes, stratification axis, seed, source SHA, audit-findings link

### 6. Optional deeper pass
Offer to chain to `fiftyone-dataset-curation` for interactive analysis.

### 7. Final report
Write `docs/datasets/<YYYY-MM-DD>-<name>.md`:
- Source + license
- Audit findings
- Curation actions (X dupes removed, Y bad clips dropped)
- Final splits + sizes
- Stratification axis + verification (no signer in both train and val/test)
- Integration plan: which training scripts will use it

## Anti-patterns
- Splitting ASL data without signer stratification (signer leak)
- Removing duplicates without checking — some datasets ship augmentations as separate samples
- Skipping audit on "official" datasets — popsign has documented NaN sentinels
