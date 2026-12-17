# 0010. Self-contained comparison page with sandboxed previews

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README's goal is to make the before/after effect "tangible".

## Decision

`05_benchmark.py` writes one `outputs/comparison.html` with a tab per test prompt, base/distilled/teacher panels, score badges and a preview/code toggle. Model outputs are embedded with `srcdoc` in iframes with `sandbox="allow-same-origin"` (scripts disabled) and HTML-escaped in the code view.

## Consequences

### Positive

- One file to open or share; no server.
- Generated HTML cannot run scripts in the report.

### Negative

- The report embeds every output twice, so it grows quickly (148 KB for 3 tests).

## Alternatives considered

Not documented.

## Evidence

- 05_benchmark.py (srcdoc_escape, iframe sandbox, comparison_html)
- runs/2026-03-07_20-39-23/outputs/comparison.html (structure)
- Commit d9eb9b2
