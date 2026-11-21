# stat: return last sample instead of panicking in weighted Quantile at p=1

- **Repo:** gonum/gonum (8464★)
- **PR:** https://github.com/gonum/gonum/pull/2141
- **Type:** bug
- **Status:** open
- **Opened:** 2026-11-21
- **Closed/merged:** -
- **Issue:** gonum/gonum#2140
- **Diff:** +20 -2 in 2 files
- **Languages:** Go

## What

Weighted Quantile panicked with "impossible" at p=1 on amd64: sumWeights comes from floats.Sum, which adds in a different order than the running sum in empiricalQuantile and linInterpQuantile, so the running sum can end one ULP short of p*sumWeights.

## How

Both functions now return the last sample when the loop falls through, as type7Quantile already does. Adds TestQuantileWeightsRounding.

## Impact

The test fails on amd64 without the change (passes on arm64 either way). go test ./stat/... passes on amd64 and arm64.
