# 0008. Use one narrow, checkable task: single-file HTML landing pages from fixed prompts

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README says the scale is "deliberately minimal, designed to illustrate the concept".

## Decision

`scenarios/prompts.json` holds a system prompt that demands only raw HTML with inline CSS and required sections, plus training and test prompts describing businesses. All steps strip outer Markdown fences and save `.html` outputs.

## Consequences

### Positive

- Output quality is visible at a glance and can be scored with simple heuristics (ADR-0009).

### Negative

- The prompt file has 18 training and 3 test prompts, while the README says 48 and 5 (A-001).

## Alternatives considered

Not documented.

## Evidence

- scenarios/prompts.json (structure: system_prompt, 18 training_prompts, 3 test_prompts)
- README.md (Prompt dataset)
- run_pipeline.py (--count help "all 18")
- Commit d9eb9b2
