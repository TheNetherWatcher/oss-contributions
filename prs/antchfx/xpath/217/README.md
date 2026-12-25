# Fix quadratic sorting of nodes in document order
antchfx/xpath · https://github.com/antchfx/xpath/pull/217 · performance · open · opened 2026-12-25

## What we did
Sorting results in document order counted the preceding siblings of every node. Keeps the sibling indexes in a map while sorting, for 64 nodes or more.

## How we caught it
Found by profiling the expressions that were still slow after the last() change.

## Why this fix
Each sibling is counted once. Short lists keep the old way because it is faster for them.

## Results
16,000 items: //item[position()>1] 963 ms to 8.0 ms, a union 2,346 ms to 13.1 ms. Allocations grow by up to 45%. Same results in 24,000 random cases.

## Outcome
Open.
