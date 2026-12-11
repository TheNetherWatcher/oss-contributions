# doc: Subset and Slice return a view, not a copy
samber/lo · https://github.com/samber/lo/pull/1106 · docs · open · opened 2026-12-11

## What we did
Subset's docstring, README and docs page said it returns a copy, but it returns collection[offset:offset+length], so writes and appends to the result change the input. Fixed the wording in all three places, plus the stale Slice README/docs wording.

## How we caught it
Self-sourced by reading slice.go: the sibling helpers Take/Drop copy, Subset doesn't. Repro: Subset([1 2 3 4 5], 1, 2), set sub[0]=99 and append 77 → input becomes [1 99 3 77 5].

## Why this fix
#785 (merged 2026-02) already chose "view, not copy" for Slice's docstring, so matching the docs to the code follows the maintainer's own precedent; changing Subset to copy would be a behavior change and an extra allocation. Offered that as an alternative in the PR.

## Outcome
Open, awaiting review.
