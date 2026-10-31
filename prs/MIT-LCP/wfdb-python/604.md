# Fix resample_sig for signals starting with NaN

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/604
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** -
- **Diff:** +27 -2 in 3 files
- **Languages:** Python

## What

resample_sig returned all NaN if the input began with NaN.

## How

Passes limit_direction='both' to pd.Series.interpolate so leading NaNs take the first valid value before FFT resampling.
