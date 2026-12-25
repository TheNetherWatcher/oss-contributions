# Vectorize the search for flat peaks in find_peaks

- **Repo:** MIT-LCP/wfdb-python (869★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/1035
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-12-24
- **Closed/merged:** 2026-12-24
- **Issue:** -
- **Diff:** +19 -13 in 3 files
- **Languages:** Python

## What

find_peaks paired the sides of flat peaks in a Python loop.

## How

Pairs neighbouring slope changes with NumPy.

## Impact

8 h signal: 1.29 s to 0.055 s. Same peaks on 60,000 random inputs.
