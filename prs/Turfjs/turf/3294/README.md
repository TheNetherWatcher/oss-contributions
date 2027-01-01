# @turf/line-chunk: make chunking linear in the number of chunks
Turfjs/turf · https://github.com/Turfjs/turf/pull/3294 · performance · open · opened 2027-01-01

## What we did
Cutting a line into chunks walked the line from its first point for every chunk, so long GPS tracks took quadratic time. Measure the line once and only pass the points around each chunk to the existing slicing function.

## How we caught it
Read the source looking for hidden quadratic loops, then timed it at doubling sizes: each doubling took about four times as long.

## Why this fix
The slicing function is still used, so open fixes to it also reach the chunks. The first version dropped repeated points on a cut; comparing with the old code caught it.

## Results
A track of 8,000 points cut into 100 m chunks goes from 1,040 ms to 3 ms. The output was the same, apart from floating point rounding, on 2.5 million random lines.

## Outcome
Open.
