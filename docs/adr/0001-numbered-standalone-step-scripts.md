# 0001. Split the workflow into five numbered scripts that also run standalone

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README presents distillation as a 5-step workflow meant to be understood step by step, and documents running each step by hand with a shared `--run-dir`.

## Decision

Each step is its own top-level script (`01_extract_knowledge.py` … `05_benchmark.py`) exposing one function (`generate_teacher_data`, `run_baseline`, `finetune`, `run_distilled`, `generate_comparison`) that takes an optional `paths` dict. When run alone, each script builds its own paths with a local `_make_default_paths(run_dir)`; when orchestrated, the paths come from the pipeline state.

## Consequences

### Positive

- Each step can be read, run and debugged on its own, which suits the educational aim.
- One function per step makes orchestration a thin wrapper.

### Negative

- `_make_default_paths` is duplicated five times and must stay in sync with `create_run_directory` in `run_pipeline.py`.
- Digit-leading filenames are not importable normally; the orchestrator relies on `importlib.import_module`.
- Prompt loading reads `scenarios/prompts.json` relative to the current directory, so scripts must be run from the repo root.

## Alternatives considered

A single module or package with sub-commands (not used).

## Evidence

- 01_extract_knowledge.py … 05_benchmark.py (`_make_default_paths`, `__main__` blocks)
- README.md (Running steps manually)
- run_pipeline.py (import_module calls)
- Commit d9eb9b2
