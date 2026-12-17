# 0003. Isolate every run in runs/<run-id>/ with config and results files

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The run_pipeline docstring says "Each run gets a timestamped subfolder under runs/ so nothing is overwritten. All paths are created once at init and carried in the state — no script creates directories independently."

## Decision

`create_run_directory()` creates the whole tree once (data, adapters, outputs/before|after|teacher) and returns every path. `run_config.json` stores the CLI arguments plus paths and start time; `run_results.json` stores the final graph state with total elapsed time. One complete sample run (`runs/2026-03-07_20-39-23`) is committed, without adapters.

## Consequences

### Positive

- Runs never overwrite each other; each run is self-describing.
- The committed run lets readers see results without Apple Silicon or an API key.

### Negative

- The standalone scripts still create their own directories, contradicting the docstring when run alone.
- `.gitignore` ignores `runs/adapters/*`, which does not match the real `runs/<id>/adapters` layout, and its comment says only `comparison.html` is kept while the whole sample run is committed (A-009).

## Alternatives considered

Overwriting a single output folder (rejected by the docstring).

## Evidence

- run_pipeline.py (create_run_directory, main)
- runs/2026-03-07_20-39-23/run_config.json, run_results.json
- .gitignore
- Commit d9eb9b2
