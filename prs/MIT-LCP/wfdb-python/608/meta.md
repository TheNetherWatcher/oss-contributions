# Keep invalid samples invalid in smooth_frames

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/608
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** -
- **Diff:** +29 -5 in 3 files
- **Languages:** Python

## What

With multiple samples per frame, smooth_frames averaged the invalid sample value in, producing large plausible-looking values instead of NaN.

## How

After averaging frames in digital units, frames containing an invalid sample are set to invalid/NaN, matching WFDB C library meansamp(); test added.
