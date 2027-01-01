# @turf/line-chunk: make chunking linear in the number of chunks

- **Repo:** Turfjs/turf (10606★)
- **PR:** https://github.com/Turfjs/turf/pull/3294
- **Type:** performance
- **Status:** open
- **Opened:** 2027-01-01
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +65 -15 in 5 files
- **Languages:** TypeScript

## What

Cutting a line into chunks walked the line from its first point for every chunk, so long GPS tracks took quadratic time.

## How

Measure the line once and only pass the points around each chunk to the existing slicing function.

## Impact

A track of 8,000 points cut into 100 m chunks goes from 1,040 ms to 3 ms. The output was the same, apart from floating point rounding, on 2.5 million random lines.
