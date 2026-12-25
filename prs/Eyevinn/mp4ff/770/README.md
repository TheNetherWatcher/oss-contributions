# fix(mp4): get sample durations in linear time in GetSampleData
Eyevinn/mp4ff · https://github.com/Eyevinn/mp4ff/pull/770 · performance · open · opened 2026-12-25

## What we did
GetSampleData searched the duration table from the start for every sample. Follows the table along with the samples.

## How we caught it
Found by reading the sample code and timing it on an FFmpeg file; not reported before.

## Why this fix
The samples are read in order, so the position in the table only moves forward.

## Results
One hour of video with a variable frame rate: 2,238 ms to 1.3 ms.

## Outcome
Open.
