# fix[percentile]: compute nearest rank without floating-point drift

- **Repo:** toss/es-toolkit (11409★)
- **PR:** https://github.com/toss/es-toolkit/pull/2260
- **Type:** bug
- **Status:** closed-unmerged
- **Opened:** 2026-12-11
- **Closed/merged:** 2026-12-17
- **Issue:** toss/es-toolkit#2259
- **Diff:** +15 -2 in 4 files
- **Languages:** TypeScript

## What

percentile computed the rank as ceil(n * (p / 100)); p / 100 is inexact in floating point, so 100 * 0.07 = 7.000000000000001 and the ceil picked the next element (7th percentile of 1..100 returned 8).

## How

Multiply before dividing: ceil((n * p) / 100), exact for integer percentiles, in both the number and bigint versions. Tests for the issue's cases in both specs.

## Impact

27 off-by-one inputs across integer percentiles on lists up to length 200 now return the nearest rank. New tests fail before the change; full suite passes.
