# Fix reading formats without a styles part or with differential formats
dhatim/fastexcel · https://github.com/dhatim/fastexcel/pull/671 · bug · open · opened 2026-12-24

## What we did
With formats enabled, the reader could not open a workbook without a styles part, and a conditional format could replace a cell's own format. Skips format reading when the part is missing, and ignores the dxfs section.

## How we caught it
Found by reading the source and reproducing it; no existing report found.

## Why this fix
The styles part is optional in the file format, and conditional formats keep their own number format ids.

## Results
One test per bug, both fail before and pass after. All 120 reader tests pass.

## Outcome
Open, awaiting review.
