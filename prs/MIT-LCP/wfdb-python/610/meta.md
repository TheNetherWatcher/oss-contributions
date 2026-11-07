# Use NumPy for the digital range check in check_sig_cohesion

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/610
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** -
- **Diff:** +58 -4 in 3 files
- **Languages:** Python

## What

check_sig_cohesion's digital range check used built-in min/max over NumPy arrays, ~85% of wrsamp time on large records.

## How

Uses np.min/np.max in single-frequency and expanded paths in _signal.py; adds TestSigCohesion.

## Impact

check_sig_cohesion 2.41s to 0.07s; wrsamp 2.85s to 0.45s (format 16, 57.6M samples)
