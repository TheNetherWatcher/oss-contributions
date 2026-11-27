# perf(pseudos): index sibling positions for :nth-*
fb55/css-select · https://github.com/fb55/css-select/pull/1954 · performance · open · opened 2026-11-27

## What we did
The four :nth-* pseudos counted an element's position by rescanning all earlier siblings each time, making a list O(n^2). Positions are now recorded while scanning and the scan resumes where it stopped, so each sibling list is walked once per compiled query.

## How we caught it
Self-sourced: a scout read css-select (the engine under cheerio) and benchmarked selectors by sibling count. :first-child, ~, +, :has, :not and :is scaled linearly; only :nth-* went quadratic.

## Why this fix
Reuses the repo's cacheResults contract (same staleness rule as cacheParentResults) and keeps the original loop untouched as the uncached/fallback path. A first version indexed the whole row up front and made a single is() on the first of 1000 siblings 60x slower; making the scan lazy and resumable removed that.

## Results
1k siblings 20-29x faster, 16k siblings 125-450x faster, small lists unchanged; 59k random selector/document pairs identical to the old version.

## Outcome
Open, awaiting review.
