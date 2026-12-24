# Fix reading formats without a styles part or with differential formats

- **Repo:** dhatim/fastexcel (921★)
- **PR:** https://github.com/dhatim/fastexcel/pull/671
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-24
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +79 -2 in 2 files
- **Languages:** Java

## What

With formats enabled, the reader could not open a workbook without a styles part, and a conditional format could replace a cell's own format.

## How

Skips format reading when the part is missing, and ignores the dxfs section.

## Impact

One test per bug, both fail before and pass after. All 120 reader tests pass.
