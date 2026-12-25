# Fix quadratic sorting of nodes in document order

- **Repo:** antchfx/xpath (743★)
- **PR:** https://github.com/antchfx/xpath/pull/217
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +128 -7 in 3 files
- **Languages:** Go

## What

Sorting results in document order counted the preceding siblings of every node.

## How

Keeps the sibling indexes in a map while sorting, for 64 nodes or more.

## Impact

16,000 items: //item[position()>1] 963 ms to 8.0 ms, a union 2,346 ms to 13.1 ms. Allocations grow by up to 45%. Same results in 24,000 random cases.
