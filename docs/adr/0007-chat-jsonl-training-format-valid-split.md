# 0007. Chat-format JSONL training data with the validation set taken from the training set

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

mlx-lm LoRA expects `train.jsonl` and optionally `valid.jsonl` in its data directory.

## Decision

Teacher completions are fence-stripped and saved as `teacher_data.jsonl` (system, prompt, completion) and as mlx chat records (`messages` with system/user/assistant) in `data/train.jsonl`. `data/valid.jsonl` is the last min(5, N) training records.

## Consequences

### Positive

- Standard chat format; same system prompt at train and inference time.

### Negative

- Validation fully overlaps training (in the committed run all 3 records are in both), so validation loss cannot detect overfitting (A-004).

## Alternatives considered

A held-out validation split (not used).

## Evidence

- 01_extract_knowledge.py (train_records, valid_count)
- runs/2026-03-07_20-39-23/data/train.jsonl, valid.jsonl (3 lines each)
- Commit d9eb9b2
