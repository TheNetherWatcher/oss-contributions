# Handle vertical points in OrientedBoundingBox
UglyToad/PdfPig · https://github.com/UglyToad/PdfPig/pull/1594 · bug · open · opened 2026-12-25

## What we did
OrientedBoundingBox returned NaN for points with the same X. Uses an angle of 90 degrees for a vertical line.

## How we caught it
Found by testing the geometry functions with degenerate input; not reported before.

## Why this fix
The slope is undefined only in this case, and the angle is known.

## Results
Three vertical points give a box from the first to the last.

## Outcome
Open.
