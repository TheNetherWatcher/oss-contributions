# fix(mp4): get sample durations in linear time in GetSampleData

- **Repo:** Eyevinn/mp4ff (670★)
- **PR:** https://github.com/Eyevinn/mp4ff/pull/770
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +37 -1 in 3 files
- **Languages:** Go

## What

GetSampleData searched the duration table from the start for every sample.

## How

Follows the table along with the samples.

## Impact

One hour of video with a variable frame rate: 2,238 ms to 1.3 ms.
