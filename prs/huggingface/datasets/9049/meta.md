# Speed up numpy formatting of numeric columns

- **Repo:** huggingface/datasets (22141★)
- **PR:** https://github.com/huggingface/datasets/pull/9049
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-15
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +51 -1 in 2 files
- **Languages:** Python

## What

NumpyArrowExtractor turned every numeric ChunkedArray into a Python list row by row, scanned it for nested arrays, then rebuilt a NumPy array, so numeric columns paid O(N) Python object boxing on every numpy/torch-formatted access.

## How

Non-empty integer/float ChunkedArrays now go through Arrow's bulk to_numpy(zero_copy_only=False) plus a copy, keeping output writable and independent; all other types keep the old path. Checked against the old method on 2,000 random typed cases (nulls, sliced chunks, extremes).

## Impact

ds[:] on 1M rows 841 ms -> 15 ms; batched iteration 836 ms -> 25 ms (17-56x).
