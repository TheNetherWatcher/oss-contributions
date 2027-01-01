# TGA: Fix source region and subsampling

- **Repo:** haraldk/TwelveMonkeys (2164★)
- **PR:** https://github.com/haraldk/TwelveMonkeys/pull/1459
- **Type:** bug
- **Status:** open
- **Opened:** 2027-01-01
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +68 -14 in 2 files
- **Languages:** Java

## What

Reading the lower part of a top-down TGA image returned black rows, and shrinking while reading could pick the wrong pixels or lose the last column.

## How

Stop reading after the requested rows for both row orders, and count skipped pixels from the requested area using the shared helper.

## Impact

Cropped and shrunk TGA reads now match the full image on all TGA samples; the new tests fail on the old code.
