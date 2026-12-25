# Find the intersection of a line with a straight Bezier curve

- **Repo:** UglyToad/PdfPig (2663★)
- **PR:** https://github.com/UglyToad/PdfPig/pull/1593
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +24 -4 in 2 files
- **Languages:** C#

## What

No intersection was found between a line and a straight, evenly spaced Bezier curve.

## How

Uses the form of the quadratic formula that also works for linear equations.

## Impact

The curve from (0, 0) to (3, 3) and the line from (0, 3) to (3, 0) meet at (1.5, 1.5).
