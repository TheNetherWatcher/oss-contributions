# Speed up eles.tarjanStronglyConnected() on graphs with many components (#3677)
cytoscape/cytoscape.js · https://github.com/cytoscape/cytoscape.js/pull/3678 · performance · open · opened 2026-12-25

## What we did
Finding strongly connected components copied the remaining collection once per component. Collects all components first and removes them from the collection once at the end.

## How we caught it
Found by reading the graph algorithms and timing them on growing graphs; filed as #3677 with the PR.

## Why this fix
It uses the library's own merge and difference, and keeps the result order.

## Results
4,000-node acyclic graph: 19 s to 0.03 s. Same results and order on 1,500 random graphs.

## Outcome
Open.
