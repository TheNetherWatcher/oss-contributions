# Use the last RR interval in compute_hr

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/601
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** MIT-LCP/wfdb-python#185
- **Diff:** +43 -5 in 3 files
- **Languages:** Python

## What

compute_hr never used the last RR interval and could return only NaN for two beats.

## How

Loop now covers every RR interval in hr.py; tests added.
