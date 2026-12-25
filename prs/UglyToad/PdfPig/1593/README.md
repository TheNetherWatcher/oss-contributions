# Find the intersection of a line with a straight Bezier curve
UglyToad/PdfPig · https://github.com/UglyToad/PdfPig/pull/1593 · bug · open · opened 2026-12-25

## What we did
No intersection was found between a line and a straight, evenly spaced Bezier curve. Uses the form of the quadratic formula that also works for linear equations.

## How we caught it
Found by testing the geometry functions with degenerate input; not reported before.

## Why this fix
It needs no cutoff. A first version with one lost valid curves, which the review found.

## Results
The curve from (0, 0) to (3, 3) and the line from (0, 3) to (3, 0) meet at (1.5, 1.5).

## Outcome
Open.
