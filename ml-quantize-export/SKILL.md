---
name: ml-quantize-export
description: |
  Quantize a trained model (INT8 / FP16) and export to ONNX, with parity validation against
  the float reference. Catches the common silent-failure mode where the exported graph
  drifts numerically from the training graph. Use when preparing a model for in-browser
  CPU/WebGPU deployment, or when latency budget requires quantization. Use when asked to
  "quantize", "export to ONNX", "prepare for deployment", or "compress for web".
allowed-tools:
  - Read
  - Edit
  - Write
  - Bash
  - AskUserQuestion
---

# /ml-quantize-export

Quantize + export + verify. Builds on this project's existing `pose_model/src/pose_model/quantize/`, `export_onnx.py`, and `export_sign_classifier_onnx.py`.

## Pick quantization mode
- **PTQ-dynamic** — no calibration data, fastest setup, decent accuracy. Default for first pass.
- **PTQ-static** — needs ~100 calibration samples, better accuracy. Use if PTQ-dynamic drops > 1%.
- **QAT** — retrain with simulated quantization. Best accuracy, expensive. Only if PTQ drops > 2%.

## Procedure

### 1. Export FP32 reference
Use existing `export_onnx.py` / `export_sign_classifier_onnx.py`. Save as `<model>-fp32.onnx`.

### 2. Quantize
- PTQ-dynamic: `onnxruntime.quantization.quantize_dynamic`
- PTQ-static: `quantize_static` with calibration from eval set
- QAT: `torch.ao.quantization.prepare_qat` → train → export

### 3. Parity validation (load-bearing)
For 100 random eval samples:
1. PyTorch float reference → `outputs_torch`
2. ONNX FP32 → `outputs_onnx_fp32` (catches export drift)
3. ONNX quantized → `outputs_onnx_quant` (catches quantization drift)

Compute:
- max-abs-diff `torch ↔ onnx_fp32` — should be < 1e-4; flag if > 1e-3
- max-abs-diff `onnx_fp32 ↔ onnx_quant` — depends on bit width
- final task metric on full eval set for each variant

### 4. Report
Write `docs/exports/<YYYY-MM-DD>-<model>.md`:
- Three variants: size + latency + task metric
- Parity table
- Recommendation: which variant to ship, caveats
- ONNX runtime version + op set

## Silent failures (check explicitly)
- **Dynamic axes mismatch**: verify export with batch=1, 2, 8 — training batch=N can hide bugs
- **Op fallback to CPU during quantization**: ORT silently demotes ops it can't INT8; check provider list
- **NaN through QuantizeLinear**: outlier weights → clip or use per-channel
- **Preprocessing drift**: letterboxing / normalization must produce identical inputs to PyTorch and ONNX paths (very common bug; verify with a 1-pixel diff test)
