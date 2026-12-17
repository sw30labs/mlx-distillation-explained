# 0012. State an explicit educational scope and exclude adversarial techniques

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The repo demonstrates a technique publicly associated with extraction campaigns.

## Decision

The README states the project is "strictly informational and educational", keeps the scale minimal, and lists what it does not cover: fake accounts, proxy rotation, rate-limit evasion, automated extraction at scale, safety stripping. The code matches that: one API key, sequential calls with a 0.5 s pause, a few dozen prompts at most.

## Consequences

### Positive

- Clear boundary for readers and reviewers.

### Negative

- The cost workbook's "Distillation Attack" title sits awkwardly with the educational framing (Q5).

## Alternatives considered

Not documented.

## Evidence

- README.md (Why this PoC exists, What this project does NOT cover)
- 01_extract_knowledge.py (time.sleep(0.5))
- cost_estimate.py (sheet title)
- Commit d9eb9b2
