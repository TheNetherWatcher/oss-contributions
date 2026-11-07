# Include the right edge of the search window in correct_peaks

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/611
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** -
- **Diff:** +19 -1 in 3 files
- **Languages:** Python

## What

correct_peaks' shift_peaks excluded ind+radius and the last sample from its search window (off-by-one), so some peaks were missed.

## How

Slice changed to sig[ind-r : min(ind+r+1, sig_len)]; tests for peak at exactly radius and at last sample.

## Impact

On record 100 with GQRS beats at radius 10, almost every peak (2271 cases) moves one sample right to a higher value; existing test expectations unchanged
