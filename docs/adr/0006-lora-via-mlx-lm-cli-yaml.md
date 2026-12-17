# 0006. Fine-tune with LoRA by writing a YAML config and calling the mlx_lm lora CLI

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

Step 3 must adapt the student cheaply on a Mac.

## Decision

`03_adapt_model.py` writes `lora_config.yaml` (rank 64, alpha = rank, dropout 0.05, scale 1.0, 16 layers, lr 2e-4, batch 1, max_seq_length 8192, seed 42, eval/save every quarter of training) and runs `python -m mlx_lm lora -c <config>` as a subprocess. Iterations default to ceil(examples / batch) × epochs.

## Consequences

### Positive

- Uses the maintained mlx-lm trainer instead of custom training code.
- The YAML is kept in the run folder as a record.

### Negative

- Defaults differ: 4 epochs in the script, 12 in run_pipeline; the committed run used 120 epochs (360 iterations) on 3 examples (A-003).
- Training output is only streamed to the console; losses are not captured in run_results.

## Alternatives considered

Full fine-tuning or the Python API of mlx-lm (not used).

## Evidence

- 03_adapt_model.py (finetune)
- runs/2026-03-07_20-39-23/lora_config.yaml
- run_pipeline.py (--epochs default 12)
- Commit d9eb9b2
