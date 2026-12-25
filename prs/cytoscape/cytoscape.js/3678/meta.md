# Speed up eles.tarjanStronglyConnected() on graphs with many components (#3677)

- **Repo:** cytoscape/cytoscape.js (11346★)
- **PR:** https://github.com/cytoscape/cytoscape.js/pull/3678
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** #3677
- **Diff:** +10 -3 in 2 files
- **Languages:** JavaScript

## What

Finding strongly connected components copied the remaining collection once per component.

## How

Collects all components first and removes them from the collection once at the end.

## Impact

4,000-node acyclic graph: 19 s to 0.03 s. Same results and order on 1,500 random graphs.
