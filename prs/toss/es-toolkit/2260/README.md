# fix[percentile]: compute nearest rank without floating-point drift
toss/es-toolkit · https://github.com/toss/es-toolkit/pull/2260 · bug · closed-unmerged · opened 2026-12-11

## What we did
percentile computed the rank as ceil(n * (p / 100)); p / 100 is inexact in floating point, so 100 * 0.07 = 7.000000000000001 and the ceil picked the next element. Now ceil((n * p) / 100) in both the number and bigint versions, with tests.

## How we caught it
Self-sourced by reading src/math/percentile.ts; a sweep over integer percentiles and list sizes up to 200 found 27 off-by-one results. Filed as #2259 first, as the PR template asks for a linked issue.

## Why this fix
n * p is an exact integer for integer percentiles, so dividing once gives the exact rank without adding an epsilon or a helper.

## Outcome
Closed without merging on 2026-12-17.
