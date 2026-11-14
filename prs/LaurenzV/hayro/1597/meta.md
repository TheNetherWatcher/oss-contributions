# hayro-jbig2: Limit the number of cells in a halftone grid

- **Repo:** LaurenzV/hayro (854★)
- **PR:** https://github.com/LaurenzV/hayro/pull/1597
- **Type:** security
- **Status:** closed-unmerged
- **Opened:** 2026-10-22
- **Closed/merged:** 2026-11-07
- **Issue:** LaurenzV/hayro#1550
- **Diff:** +18 -0 in 4 files
- **Languages:** Rust

## What

Tiny malformed JBIG2 stream could request ~17 GB for the halftone gray-scale array (grid only limited per axis).

## How

Limits grid cells to MAX_DIMENSION^2/32 (~134M) in halftone.rs; adds malformed-stream test file and test.

## Impact

~17 GB allocation request from ~100-byte stream now rejected
