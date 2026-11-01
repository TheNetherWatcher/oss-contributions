# Select ann2rr intervals by time in the record

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/622
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-11-01
- **Closed/merged:** 2026-11-01
- **Issue:** MIT-LCP/wfdb-python#617
- **Diff:** +52 -7 in 3 files
- **Languages:** Python

## What

ann2rr start_time/stop_time were compared to interval length rather than position in the record.

## How

Selects intervals by where they end in the record, inclusive of both bounds, first interval measured from start_time, matching WFDB ann2rr -f/-t; tests and changelog fragment.
