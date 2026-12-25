# Add average_beats to average waveforms around annotations
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/1043 · feature · open · opened 2026-12-25

## What we did
The existing sigavg reads files itself, so it could not average beats of a record already in memory, and it padded missing positions with zeros. Adds average_beats, which takes a loaded record and its annotations and returns the average, times and beat counts for each channel, at each channel's own frequency.

## How we caught it
The maintainer opened #1037 after reviewing our sigavg speedup (#1034); we claimed it and agreed the design there.

## Why this fix
A separate function keeps sigavg's output unchanged.

## Results
Missing samples and positions outside the record are left out. Agrees with sigavg on record 100 to within 0.0002 mV.

## Outcome
Open, awaiting review.
