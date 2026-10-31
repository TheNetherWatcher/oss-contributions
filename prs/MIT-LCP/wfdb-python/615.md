# Keep missing values missing in resample_sig

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/615
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** -
- **Diff:** +46 -5 in 3 files
- **Languages:** Python

## What

resample_sig returned interpolated filler values as real data, hiding where input was missing.

## How

After filling and resampling, output samples within half an output spacing (at least one input sample) of an input NaN are set back to NaN; non-NaN signals unchanged.
