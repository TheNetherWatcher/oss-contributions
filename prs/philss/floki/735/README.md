# Fix quadratic matching of position pseudo-classes
philss/floki · https://github.com/philss/floki/pull/735 · performance · open · opened 2026-12-25

## What we did
Matching :nth-child, :first-child and the other position pseudo-classes went through all siblings of every candidate node. Calculates the positions of all nodes once per search, only for the pseudo-classes in the selector.

## How we caught it
Found by reading the selector code and timing it on growing tables; not reported before.

## Why this fix
One pass over each list of siblings gives every position, so the time follows the size of the document.

## Results
4,000 table rows: tr:nth-child(2n+1) 453 ms to 7.7 ms, tr:nth-of-type(2) 834 ms to 6.1 ms. Selectors that match few nodes before the position check can be slower (4.6 ms to 7.6 ms). Same results in 29,700 random cases.

## Outcome
Open.
