# WebP: Fix subsampling of lossy images
haraldk/TwelveMonkeys · https://github.com/haraldk/TwelveMonkeys/pull/1460 · bug · open · opened 2027-01-01

## What we did
Shrinking a lossy WebP while reading returned wrong pixels for factors that do not divide 16, and ignored the start offset. Count skipped pixels from the requested area across the whole image instead of restarting in every 16x16 block.

## How we caught it
Reading the source, then comparing cropped and shrunk reads with the full image.

## Why this fix
Lossless WebP already sampled this way; only the lossy path restarted per block.

## Results
Shrunk reads now match the full image on all WebP samples; the new test fails on the old code.

## Outcome
Open.
