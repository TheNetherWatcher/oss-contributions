# stat: return last sample instead of panicking in weighted Quantile at p=1
gonum/gonum · https://github.com/gonum/gonum/pull/2141 · bug · open · opened 2026-11-21

## What we did
Weighted Quantile panicked with "impossible" at p=1 on amd64: sumWeights comes from floats.Sum, which adds in a different order than the running sum in empiricalQuantile and linInterpQuantile, so the running sum can end one ULP short of p*sumWeights. Both functions now return the last sample when the loop falls through, as type7Quantile already does. Adds TestQuantileWeightsRounding.

## How we caught it
Self-filed: we found it while reading the code, opened issue #2140 with a reproduction, then sent this PR against it.

## Why this fix
Reusing type7Quantile's behaviour keeps the three estimators consistent at the boundary.

## Results
The test fails on amd64 without the change (passes on arm64 either way). go test ./stat/... passes on amd64 and arm64.

## Outcome
Open, awaiting review.
