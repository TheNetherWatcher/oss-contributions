# Fix #6972: `commentary:false` searches time out
danbooru/danbooru · https://github.com/danbooru/danbooru/pull/7049 · performance · merged · opened 2026-12-05

## What we did
Use NOT EXISTS on undeleted commentaries, the same query -has:commentary uses.

## How we caught it
Issue #6972; reproduced on scratch Postgres 18 with the SQL Rails generates.

## Why this fix
NOT NULL columns and one commentary per post make the two predicates equivalent, and the new one matches an existing query.

## Results
20k-post equivalence check (symmetric difference 0) and 2M-post timings.

## Outcome
Merged on 2026-12-06.
