# Check that QRS indices are increasing in compute_hr

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/603
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** MIT-LCP/wfdb-python#602
- **Diff:** +37 -1 in 3 files
- **Languages:** Python

## What

compute_hr gave ZeroDivisionError, inf or negative heart rate for non-increasing QRS indices.

## How

Raises ValueError naming the first offending pair when qrs_inds is not strictly increasing; docstring and tests updated.
