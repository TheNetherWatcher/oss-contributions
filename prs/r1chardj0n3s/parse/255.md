# Parse zero-precision exponents formatted without a decimal point

- **Repo:** r1chardj0n3s/parse (1798★)
- **PR:** https://github.com/r1chardj0n3s/parse/pull/255
- **Type:** bug
- **Status:** open
- **Opened:** 2026-10-09
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +20 -1 in 2 files
- **Languages:** Python

## What

parse.parse('{:.0e}', '1e+05') returned None, so parse wasn't the inverse of format for zero-precision exponents.

## How

When precision is explicitly 0, the e/E mantissa regex matches a bare integer (\d+), same approach as the f/F fix in #227; plain {:e} stays strict; regression tests added.
