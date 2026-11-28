# perf(date): reuse Intl.DateTimeFormat for month and weekday names
harttle/liquidjs · https://github.com/harttle/liquidjs/pull/1022 · performance · open · opened 2026-11-28

## What we did
LiquidDate.format() now keeps one formatter per locale and options in a capped Map, the same pattern #1003 uses for timezone formatters.

## How we caught it
A Sonnet scout read liquidjs source after #1003 cached only the timezone formatter and noticed the name lookups still constructed one per call; benchmarked with renderSync on the built package.

## Why this fix
Constructing Intl.DateTimeFormat is far costlier than using one, and the repo already had an accepted caching pattern for exactly this, so reusing it keeps the diff small and familiar.

## Results
en-US/ja-JP, two formats: 41.1/42.6/46.0/45.2 us -> 2.4/2.4/2.4/2.6 us per date on Node 24, M4 Pro.

## Outcome
Open, awaiting review.
