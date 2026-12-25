# Vectorize the averaging loop in sigavg

- **Repo:** MIT-LCP/wfdb-python (869★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/1034
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-12-24
- **Closed/merged:** 2026-12-24
- **Issue:** -
- **Diff:** +55 -11 in 3 files
- **Languages:** Python

## What

sigavg added up beats one sample at a time in Python.

## How

Adds up all beats at once for each window position.

## Impact

36,000 beats: 0.82 s to 0.059 s; 12 signals with a wide window: 2.17 s to 0.031 s. Identical results.
