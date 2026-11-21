# Return 0 from calc_mean_hr when filters remove all intervals

- **Repo:** MIT-LCP/wfdb-python (863★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/636
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-11-21
- **Closed/merged:** 2026-11-21
- **Issue:** MIT-LCP/wfdb-python#635
- **Diff:** +25 -3 in 3 files
- **Languages:** Python,reStructuredText

## What

calc_mean_hr checked for an empty rr before applying min_rr/max_rr, so when the filters removed every interval it returned nan with a Mean of empty slice warning.

## How

The empty check now runs after the filters, so that case returns 0 like empty input does. Tests added in tests/test_hr.py for empty input, each filter removing everything (samples and seconds) and a normal filtered mean; towncrier entry in changelog.d.

## Impact

The filtered-empty tests fail without the fix. uv run pytest -m "not network" passes (351); ruff format --check and ruff check clean.
