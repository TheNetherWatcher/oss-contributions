# Document and test what the XQRS backsearch skip relies on

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/598
- **Type:** test
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** MIT-LCP/wfdb-python#597
- **Diff:** +37 -3 in 2 files
- **Languages:** Python

## What

Documents and tests assumptions behind the XQRS backsearch skip.

## How

Adds explanatory comment in _backsearch and test_xqrs_backsearch_skip_assumptions checking qrs_thr and last_qrs_peak_num invariants.
