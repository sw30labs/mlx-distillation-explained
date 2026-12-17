# Architecture Decision Records

Retrospective ADRs for the MLX distillation PoC, written 2026-12-17 from a full read of `main` at d9eb9b2 (all Python, config, prompts, README and git history; the committed sample run, generated HTML and images read by structure only). Rationale is only stated where the repo evidences it; anything inferred is logged in [../assumptions.md](../assumptions.md).

Format: Title; Status; Context; Decision; Consequences (positive/negative); Alternatives considered; Evidence.

| # | Decision | Status |
|---|----------|--------|
| [0001](0001-numbered-standalone-step-scripts.md) | Split the workflow into five numbered scripts that also run standalone | Accepted (retrospective) |
| [0002](0002-langgraph-orchestrator-verify-edges.md) | Orchestrate with LangGraph and verify artifacts between steps | Accepted (retrospective) |
| [0003](0003-per-run-directory-and-run-metadata.md) | Isolate every run in runs/<run-id>/ with config and results files | Accepted (retrospective) |
| [0004](0004-anthropic-teacher-with-local-mlx-option.md) | Teacher is a Claude model over the Anthropic API, with an optional local MLX teacher | Accepted (retrospective) |
| [0005](0005-llama-3-1-8b-4bit-mlx-student.md) | Student is Llama 3.1 8B Instruct 4-bit on MLX, Apple Silicon only | Accepted (retrospective) |
| [0006](0006-lora-via-mlx-lm-cli-yaml.md) | Fine-tune with LoRA by writing a YAML config and calling the mlx_lm lora CLI | Accepted (retrospective) |
| [0007](0007-chat-jsonl-training-format-valid-split.md) | Chat-format JSONL training data with the validation set taken from the training set | Accepted (retrospective) |
| [0008](0008-narrow-html-landing-page-task.md) | Use one narrow, checkable task: single-file HTML landing pages from fixed prompts | Accepted (retrospective) |
| [0009](0009-heuristic-html-quality-score.md) | Score outputs with a 0–100 regex heuristic, not a human or model judge | Accepted (retrospective) |
| [0010](0010-self-contained-comparison-report.md) | Self-contained comparison page with sandboxed previews | Accepted (retrospective) |
| [0011](0011-cost-tracking-and-xlsx-extrapolation.md) | Track API cost per request and extrapolate with an editable XLSX workbook | Accepted (retrospective) |
| [0012](0012-educational-scope-boundary.md) | State an explicit educational scope and exclude adversarial techniques | Accepted (retrospective) |
| [0013](0013-apache-2-licence-and-dotenv-secrets.md) | Apache-2.0 licence and API key kept out of git via .env | Accepted (retrospective) |

New decisions: add `NNNN-<slug>.md` with the next number and add a row here.
