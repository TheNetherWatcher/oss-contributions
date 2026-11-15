# Speed up numpy formatting of numeric columns
huggingface/datasets · https://github.com/huggingface/datasets/pull/9049 · performance · open · opened 2026-11-15

## What we did
NumpyArrowExtractor turned every numeric ChunkedArray into a Python list row by row, scanned it for nested arrays, then rebuilt a NumPy array, so numeric columns paid O(N) Python object boxing on every numpy/torch-formatted access. Non-empty integer/float ChunkedArrays now go through Arrow's bulk to_numpy(zero_copy_only=False) plus a copy, keeping output writable and independent; all other types keep the old path. Checked against the old method on 2,000 random typed cases (nulls, sliced chunks, extremes).

## How we caught it
Self-sourced by a Codex scout reading the datasets formatting layer while looking for CPU data-pipeline overhead in ML repos; reviewed and benchmarked before opening.

## Why this fix
Arrow already stores these columns as contiguous typed buffers, so a single native conversion replaces the Python round-trip with no behavior change for nulls or dtypes.

## Results
ds[:] on 1M rows 841 ms -> 15 ms; batched iteration 836 ms -> 25 ms (17-56x).

## Outcome
Open, awaiting review.
