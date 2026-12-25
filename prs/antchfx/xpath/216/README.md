# Cache the size of the child axis for last()
antchfx/xpath · https://github.com/antchfx/xpath/pull/216 · performance · open · opened 2026-12-25

## What we did
last() on the child axis counted the siblings again for every candidate node. Keeps the count for the current context node, like the other axes do.

## How we caught it
Found by timing expressions on growing documents; not reported before.

## Why this fix
The other axes already had this cache; the child axis was the only common one without it.

## Results
//item[last()] on 16,000 items: 3,378 ms to 5.2 ms, about the time of //item[1]. Positional predicates allocate up to 10% more. Same results in 24,000 random cases.

## Outcome
Open.
