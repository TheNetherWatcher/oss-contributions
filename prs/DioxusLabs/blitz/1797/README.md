# Memoise is_or_contains_block during box construction
DioxusLabs/blitz · https://github.com/DioxusLabs/blitz/pull/1797 · performance · open · opened 2026-11-27

## What we did
Cached is_or_contains_block per node for the length of one box-construction pass, so a nested inline subtree is walked once instead of once per ancestor level.

## How we caught it
Issue #700 (filed by the maintainers' Devin integration) named the O(n^2) pattern; a finder run picked it as free with fast outside merges. Timed doc.resolve() on nested span / display:contents shapes to confirm the quadratic growth only appears when a block sits inside the inline nesting.

## Why this fix
The issue asked to keep the classification (not replace it with display.outside()) and compute it once. A generation stamp reuses the repo's existing geometry_generation memo pattern and needs no whole-tree reset. Caching is limited to the construction pass because the method is public and the DOM can change between other calls.

## Results
4-11x faster at depth 400 for block-containing shapes, no change for realistic depths; WPT display + normal-flow results identical.

## Outcome
Open, awaiting review.
