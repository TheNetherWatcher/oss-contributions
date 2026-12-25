# perf: delete outlines with one traversal of the document
J-F-Liu/lopdf · https://github.com/J-F-Liu/lopdf/pull/739 · performance · open · opened 2026-12-25

## What we did
delete_outlines went through the whole document once per outline item. Collects the items and deletes them in one pass.

## How we caught it
Found by reading the code after a similar change to page deletion; not reported before.

## Why this fix
It uses the function that page deletion already uses.

## Results
500 items in 5,000 pages: 350 ms to 0.93 ms. Outlines with cycles are deleted instead of returning an error.

## Outcome
Open.
