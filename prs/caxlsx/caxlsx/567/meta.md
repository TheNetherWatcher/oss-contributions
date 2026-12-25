# Fix row_style for rows shorter than the longest one, and speed it up

- **Repo:** caxlsx/caxlsx (653★)
- **PR:** https://github.com/caxlsx/caxlsx/pull/567
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +16 -1 in 3 files
- **Languages:** Ruby

## What

Worksheet#row_style did nothing for rows shorter than the longest row, and rearranged the whole sheet on each call.

## How

Takes the cells directly from the rows.

## Impact

Short rows get the style. Styling 1,000 rows one by one: 411 ms to 1.6 ms.
