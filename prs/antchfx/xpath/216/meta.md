# Cache the size of the child axis for last()

- **Repo:** antchfx/xpath (743★)
- **PR:** https://github.com/antchfx/xpath/pull/216
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +61 -0 in 2 files
- **Languages:** Go

## What

last() on the child axis counted the siblings again for every candidate node.

## How

Keeps the count for the current context node, like the other axes do.

## Impact

//item[last()] on 16,000 items: 3,378 ms to 5.2 ms, about the time of //item[1]. Positional predicates allocate up to 10% more. Same results in 24,000 random cases.
