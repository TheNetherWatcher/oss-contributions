# Return 0 from calc_mean_hr when filters remove all intervals
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/636 · bug · merged · opened 2026-11-21

## What we did
calc_mean_hr checked for an empty rr before applying min_rr/max_rr, so when the filters removed every interval it returned nan with a Mean of empty slice warning. The empty check now runs after the filters, so that case returns 0 like empty input does. Tests added in tests/test_hr.py for empty input, each filter removing everything (samples and seconds) and a normal filtered mean; towncrier entry in changelog.d.

## How we caught it
Self-filed: we found it while reading the code, opened issue #635 with a reproduction, then sent this PR against it.

## Why this fix
Filtered-empty and empty input are the same situation to a caller, so they get the same return value.

## Results
The filtered-empty tests fail without the fix. uv run pytest -m "not network" passes (351); ruff format --check and ruff check clean.

## Outcome
Merged 2026-11-21.
