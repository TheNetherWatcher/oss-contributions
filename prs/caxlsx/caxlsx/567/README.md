# Fix row_style for rows shorter than the longest one, and speed it up
caxlsx/caxlsx · https://github.com/caxlsx/caxlsx/pull/567 · bug · open · opened 2026-12-25

## What we did
Worksheet#row_style did nothing for rows shorter than the longest row, and rearranged the whole sheet on each call. Takes the cells directly from the rows.

## How we caught it
Found by timing row styling, then noticing the unstyled rows; not reported before.

## Why this fix
The rows hold the cells already, so the transposed copy was not needed.

## Results
Short rows get the style. Styling 1,000 rows one by one: 411 ms to 1.6 ms.

## Outcome
Open.
