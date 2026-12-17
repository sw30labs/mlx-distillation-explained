# 0005. Student is Llama 3.1 8B Instruct 4-bit on MLX, Apple Silicon only

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README requires macOS on Apple Silicon and about 6–10 GB headroom for "4-bit Llama 3.1 8B + LoRA training".

## Decision

All student steps default to `mlx-community/Llama-3.1-8B-Instruct-4bit` and use mlx-lm `load`/`generate` with the tokenizer's chat template and a 4096-token output cap. The run_pipeline help text calls it a "capable baseline, clear distillation improvement".

## Consequences

### Positive

- Fits on a laptop-class Mac; quick enough for a demo (sample run ~34 min end to end).

### Negative

- No CUDA/Linux path.
- Model id is repeated as a default in four scripts.

## Alternatives considered

Not documented beyond the help text.

## Evidence

- 02_eval_baseline.py, 03_adapt_model.py, 04_eval_adapted.py, run_pipeline.py (defaults)
- README.md (Requirements)
- runs/2026-03-07_20-39-23/run_results.json (total_elapsed_seconds 2051.5)
- Commit d9eb9b2
