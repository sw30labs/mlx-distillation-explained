# 0004. Teacher is a Claude model over the Anthropic API, with an optional local MLX teacher

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README's purpose is to illustrate the distillation discussed in Anthropic's February 2026 report, using a frontier model as teacher.

## Decision

`01_extract_knowledge.py` calls `anthropic.Anthropic().messages.create` (max_tokens 8192, 0.5 s pause between calls) when the model name has no `/`; a name containing `/` is treated as a Hugging Face path and run locally through mlx-vlm, with a fallback loader that works around an mlx-vlm/transformers bug for Qwen3.5. The API key comes from the environment or `.env` via python-dotenv.

## Consequences

### Positive

- Real frontier-model outputs make the before/after effect visible.
- Local teachers (examples given: Qwen3.5-122B-A10B, Qwen3.5-27B) avoid API spend.

### Negative

- Default teacher differs by entry point: `claude-sonnet-4-6` in `01_extract_knowledge.py` and the README, `claude-opus-4-6` in `run_pipeline.py`; the committed run used Opus (A-002).
- The local-teacher path is not mentioned in the README.
- Whether training on Claude outputs in a public repo is compatible with Anthropic's terms is not discussed (Q6).

## Alternatives considered

Only API or only local (both supported instead).

## Evidence

- 01_extract_knowledge.py (_is_local_model, _load_mlx_teacher, _load_mlx_fallback, generate_teacher_data)
- run_pipeline.py (--teacher-model default)
- README.md
- runs/2026-03-07_20-39-23/run_config.json (teacher_model)
- Commit d9eb9b2
