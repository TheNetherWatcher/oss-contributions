# WebP: Fix subsampling of lossy images

- **Repo:** haraldk/TwelveMonkeys (2164★)
- **PR:** https://github.com/haraldk/TwelveMonkeys/pull/1460
- **Type:** bug
- **Status:** open
- **Opened:** 2027-01-01
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +58 -8 in 2 files
- **Languages:** Java

## What

Shrinking a lossy WebP while reading returned wrong pixels for factors that do not divide 16, and ignored the start offset.

## How

Count skipped pixels from the requested area across the whole image instead of restarting in every 16x16 block.

## Impact

Shrunk reads now match the full image on all WebP samples; the new test fails on the old code.
