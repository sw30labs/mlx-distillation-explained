# 0002. Orchestrate with LangGraph and verify artifacts between steps

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README recommends `run_pipeline.py` as the entry point because it "orchestrates all steps via LangGraph and verifies outputs between steps", and its diagram shows a Verify gate after every step.

## Decision

`run_pipeline.py` builds a `StateGraph(PipelineState)` with one node per step plus a terminal `failed` node. After each node a conditional edge checks the expected files (teacher/train JSONL non-empty, N baseline outputs, a non-empty adapter dir, N adapted outputs, the comparison page) and routes to the next step or to `failed`. Nodes catch exceptions and return an `error` string; per-step success and elapsed time accumulate in `step_results`.

## Consequences

### Positive

- Fail-fast pipeline with a readable graph that mirrors the README diagram.
- Step timings are recorded for the cost workbook.

### Negative

- The router functions write `state["error"]` directly; in LangGraph a router's changes to state are not saved, so a verification failure would likely reach `failed` with `error` unset and the script would then print PIPELINE COMPLETE and exit 0 (from code reading, not run — A-006).
- LangGraph is a heavy dependency for a strictly linear pipeline.

## Alternatives considered

A plain sequential script with checks (not used; the five steps are linear).

## Evidence

- run_pipeline.py (build_graph, check_after_*, node_*, main)
- README.md (Pipeline flow diagram)
- requirements.txt (langgraph, langchain-core)
- Commit d9eb9b2
