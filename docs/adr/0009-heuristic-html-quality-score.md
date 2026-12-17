# 0009. Score outputs with a 0–100 regex heuristic, not a human or model judge

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README notes that "Distilled quality is measured by the benchmark script's heuristic score (0-100) on generated HTML structure/styling features."

## Decision

`measure_html_quality()` collects boolean and count features (doctype, html/head/body, style tag and CSS rule count, header/footer/nav/sections, h1, h2/li counts, about/contact keywords, tag count) and `quality_score()` weights them: structure 30, styling 25, content 30, richness 15. Teacher outputs, when present, are scored the same way for a three-way comparison.

## Consequences

### Positive

- Deterministic, free and fast.

### Negative

- Measures presence of structure, not design quality or correctness; easy to max out.

## Alternatives considered

Human rating or an LLM judge (not used).

## Evidence

- 05_benchmark.py (measure_html_quality, quality_score, generate_comparison)
- README.md (Notes)
- Commit d9eb9b2
