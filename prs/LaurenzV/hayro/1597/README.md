# hayro-jbig2: Limit the number of cells in a halftone grid
LaurenzV/hayro · https://github.com/LaurenzV/hayro/pull/1597 · security / DoS hardening · open · 2026-10-22

## What we did
We capped the total number of cells in a JBIG2 halftone grid at `MAX_DIMENSION² / 32` (about 134 M). The check sits next to the existing per-axis check in the segment parser, so an oversized grid returns `GridDimension` before anything is allocated. We added the stream from the issue as a malformed test, `halftone_grid_too_large`.

## How we caught it
Issue #1550, filed by someone else (germelcar). A 102-byte stream with a 65535x65535 grid asked for about 17 GB. Our notes record it as the top pick from a security shortlist because PDFs are untrusted input.

## Why this fix
The gray-scale plane stores one `u32` per cell, but only each axis was capped, not the product. The allocation happens before any gray-scale data is read, so strict mode does not help. The new bound keeps that plane no larger than the biggest 1-bit bitmap the decoder already allows (about 537 MB). Real grids are far below it: a 600 dpi page with 4x4 patterns has about 2 M cells. The PR measured the issue's stream. Before, peak RSS grew with grid area (75 MB at 4096x4096, extrapolating to about 19 GB at the full size). After, it is rejected with peak RSS of 4 MB, and lenient mode skips the region like other region errors. We offered alternatives in the PR (bound by region size, or a budget in `DecodeSettings`) if the maintainer prefers a tighter limit.

## Outcome
Open. No reviews or comments yet.
