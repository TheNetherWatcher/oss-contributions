# Look up header field specs in dictionaries

- **Repo:** MIT-LCP/wfdb-python (869★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/1033
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-12-24
- **Closed/merged:** 2026-12-24
- **Issue:** -
- **Diff:** +48 -36 in 2 files
- **Languages:** Python

## What

Reading and writing headers looked up each field of each signal in a pandas DataFrame.

## How

Builds dictionaries from the same tables once and uses those.

## Impact

12 signals: rdheader 1.40 to 0.19 ms, wrsamp 5.81 to 0.97 ms. Same results on all 88 sample headers.
