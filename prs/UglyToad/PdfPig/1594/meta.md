# Handle vertical points in OrientedBoundingBox

- **Repo:** UglyToad/PdfPig (2663★)
- **PR:** https://github.com/UglyToad/PdfPig/pull/1594
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +15 -3 in 2 files
- **Languages:** C#

## What

OrientedBoundingBox returned NaN for points with the same X.

## How

Uses an angle of 90 degrees for a vertical line.

## Impact

Three vertical points give a box from the first to the last.
