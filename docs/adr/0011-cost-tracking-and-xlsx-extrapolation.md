# 0011. Track API cost per request and extrapolate with an editable XLSX workbook

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

Part of the README story is the economics of distillation; `cost_estimate.py` titles its sheet "Distillation Attack — Cost Impact Analysis".

## Decision

Step 1 prices each request from a hard-coded per-model table and writes `cost_report.json`. `cost_estimate.py` (optional, `--cost-estimate` or standalone) builds a three-sheet openpyxl workbook: editable assumptions in blue cells, Excel formulas for cost by example count and time by examples × epochs, a pricing reference and the actual run data.

## Consequences

### Positive

- Readers can re-estimate by editing cells instead of re-running.

### Negative

- Two pricing tables disagree: `01_extract_knowledge.py` has Opus 4.6 at $5/$25 and Haiku 4.5 at $1/$5 per MTok, `cost_estimate.py` has Opus at $15/$75 and Haiku at $0.80/$4 labelled "Claude Haiku 3.5" (A-005).
- `cost_estimate.py` reads step timings under keys the pipeline never writes (`generate_teacher_data`, `baseline_inference`, `finetune`, `distilled_inference` vs `extract_knowledge`, `eval_baseline`, `adapt_model`, `eval_adapted`), so it falls back to defaults (A-007).
- Teacher calls for test prompts are not added to the cost report (A-008).

## Alternatives considered

Not documented.

## Evidence

- 01_extract_knowledge.py (MODEL_PRICING, cost_info)
- cost_estimate.py (MODEL_PRICING, pricing_lookup, steps.get keys)
- run_pipeline.py (step_results keys, --cost-estimate)
- runs/2026-03-07_20-39-23/cost_report.json
- Commit d9eb9b2
