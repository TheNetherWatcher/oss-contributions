# Fix quadratic matching of position pseudo-classes

- **Repo:** philss/floki (2153★)
- **PR:** https://github.com/philss/floki/pull/735
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +120 -47 in 5 files
- **Languages:** Elixir

## What

Matching :nth-child, :first-child and the other position pseudo-classes went through all siblings of every candidate node.

## How

Calculates the positions of all nodes once per search, only for the pseudo-classes in the selector.

## Impact

4,000 table rows: tr:nth-child(2n+1) 453 ms to 7.7 ms, tr:nth-of-type(2) 834 ms to 6.1 ms. Selectors that match few nodes before the position check can be slower (4.6 ms to 7.6 ms). Same results in 29,700 random cases.
