# Fix rr2ann with times and with a symbol column

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/612
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** -
- **Diff:** +50 -2 in 3 files
- **Languages:** Python

## What

rr2ann truncated times to samples when as_time=True and raised TypeError with a symbol column.

## How

Rounds times to samples instead of astype(int64) truncation and fixes symbol-column handling in hr.py; tests added.
