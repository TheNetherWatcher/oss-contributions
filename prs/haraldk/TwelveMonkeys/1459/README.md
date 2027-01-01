# TGA: Fix source region and subsampling
haraldk/TwelveMonkeys · https://github.com/haraldk/TwelveMonkeys/pull/1459 · bug · open · opened 2027-01-01

## What we did
Reading the lower part of a top-down TGA image returned black rows, and shrinking while reading could pick the wrong pixels or lose the last column. Stop reading after the requested rows for both row orders, and count skipped pixels from the requested area using the shared helper.

## How we caught it
Reading the source, then comparing cropped and shrunk reads with the full image.

## Why this fix
Open PR #1448 fixes the same mistakes for BMP, so this follows the same approach.

## Results
Cropped and shrunk TGA reads now match the full image on all TGA samples; the new tests fail on the old code.

## Outcome
Open.
