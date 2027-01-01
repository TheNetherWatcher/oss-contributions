# Speed up linemerge when many lines share an endpoint

- **Repo:** abey79/vpype (1001★)
- **PR:** https://github.com/abey79/vpype/pull/945
- **Type:** performance
- **Status:** open
- **Opened:** 2027-01-01
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +105 -1 in 2 files
- **Languages:** Python

## What

Merging lines got much slower on unreleased main when many lines meet at one point, because every line at that point was checked one by one for each join, including lines already merged.

## How

Compare the lines with NumPy when more than 50 share a point, and drop merged lines from the index once they are the majority. Smaller cases keep the existing loop.

## Impact

On 20,000 rays from one point merging goes from 59 s to 6.8 s, and ordinary drawings take the same time; output was the same on 800 random drawings.
