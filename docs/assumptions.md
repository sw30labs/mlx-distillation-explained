# Assumptions register

Assumptions made while writing the retrospective ADRs on 2026-12-17 (reviewed commit d9eb9b2). Items marked "from code reading" were not executed.

| ID | Assumption | Why it was needed | Evidence / source | How to verify | Confidence | Status |
|----|------------|-------------------|-------------------|---------------|------------|--------|
| A-001 | README counts (48 training, 5 test prompts) are stale; the repo has 18 and 3. `cost_estimate.py` also hard-codes 48 in its tables. | ADR-0008 | scenarios/prompts.json; README.md; run_pipeline.py help; cost_estimate.py POPULATIONS | Ask Pedro which set is current | high | open |
| A-002 | The intended default teacher is unclear: Sonnet 4.6 (README, step 1) or Opus 4.6 (run_pipeline, committed run). | ADR-0004 | 01_extract_knowledge.py; run_pipeline.py; run_config.json | Ask Pedro | high | open |
| A-003 | The committed run (3 examples, 120 epochs) was a deliberate demo setting, not the recommended configuration. | ADR-0006 | runs/2026-03-07_20-39-23/run_config.json, lora_config.yaml | Ask Pedro | medium | open |
| A-004 | Using the last training records as validation was a shortcut, not a deliberate choice. | ADR-0007 | 01_extract_knowledge.py (valid_count) | Ask Pedro | medium | open |
| A-005 | One of the two pricing tables is outdated; which one is correct was not checked against Anthropic's current price list. | ADR-0011 | 01_extract_knowledge.py MODEL_PRICING vs cost_estimate.py | Check Anthropic pricing page | medium | open |
| A-006 | A verification failure in run_pipeline would be reported as success, because LangGraph does not keep changes a router makes to state. | ADR-0002 | run_pipeline.py check_after_* write state["error"]; main() checks final_state error | Force a failure (e.g. delete an output) and run | medium | open |
| A-007 | `cost_estimate.py` was written against older step names and never updated after the node rename. | ADR-0011 | cost_estimate.py steps.get(...) keys vs run_pipeline.py results keys | Run cost_estimate on the sample run and inspect the Run Data sheet | high | open |
| A-008 | Leaving teacher test-prompt calls out of cost_report.json was an oversight. | ADR-0011 | 01_extract_knowledge.py (test-output loop has no cost accounting) | Ask Pedro | medium | open |
| A-009 | Adapters were left out of the sample run on purpose (size), and the `runs/adapters/*` ignore rule is a leftover from an earlier layout. | ADR-0003 | .gitignore; git ls-files (no adapters) | Ask Pedro | medium | open |
| A-010 | The 2025 copyright year in headers was copied from a template. | ADR-0013 | Script headers; git log (first commit 2026-02-24) | Ask Pedro | low | open |
| A-011 | The README diagram's "70B+ params" figure for Claude Sonnet 4.6 is not sourced in the repo. | README accuracy | README.md mermaid diagram | Ask Pedro / remove | high | open |
| A-012 | images/*.png, the generated HTML outputs and comparison.html were reviewed by structure only, not visually. | Read coverage | images/, runs/.../outputs/ | n/a | high | open |

## Open questions for the maintainer

- Q1 (A-001, A-002) README says 48/5 prompts and a Sonnet teacher; the repo has 18/3 prompts and run_pipeline defaults to Opus. Which is current?
- Q2 (A-006) From code reading, a failed verification would still print PIPELINE COMPLETE and exit 0 because the routers mutate state. Not run — want it fixed?
- Q3 (A-005, A-007) The two pricing tables disagree, and cost_estimate.py reads step names the pipeline doesn't write, so its timing figures fall back to defaults. Fix or retire the workbook?
- Q4 (A-004) The validation set is a copy of training records. Keep it for the demo or add a held-out split?
- Q5 The workbook is titled "Distillation Attack — Cost Impact Analysis" while the README stresses an educational scope. Intended?
- Q6 Is publishing a pipeline that fine-tunes on Claude outputs fine with you under Anthropic's terms? The README frames it as educational, but the repo doesn't say.
