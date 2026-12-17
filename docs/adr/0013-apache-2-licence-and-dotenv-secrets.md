# 0013. Apache-2.0 licence and API key kept out of git via .env

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The repo is public on GitHub (initial commit from the ai-agents-cybersecurity account).

## Decision

The repo carries the Apache 2.0 `LICENSE` (initial commit f8211a7) and Apache headers on the step scripts. Secrets are read with python-dotenv; `.env` is git-ignored and `.env.example` documents the variable name only.

## Consequences

### Positive

- Clear reuse terms; no key in the tree (secrets scan clean at d9eb9b2).

### Negative

- Script headers say "Copyright 2025" while the repo history starts in February 2026 (A-010).
- `cost_estimate.py` has no licence header while the step scripts do.

## Alternatives considered

Not documented.

## Evidence

- LICENSE
- 01–05 script headers
- .gitignore (.env)
- .env.example
- Commits f8211a7, d9eb9b2
