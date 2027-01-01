# Speed up linemerge when many lines share an endpoint
abey79/vpype · https://github.com/abey79/vpype/pull/945 · performance · open · opened 2027-01-01

## What we did
Merging lines got much slower on unreleased main when many lines meet at one point, because every line at that point was checked one by one for each join, including lines already merged. Compare the lines with NumPy when more than 50 share a point, and drop merged lines from the index once they are the majority. Smaller cases keep the existing loop.

## How we caught it
Timed merging on several kinds of drawings before and after a recent change (#900) that made it prefer straight continuations.

## Why this fix
Using NumPy everywhere made ordinary drawings up to twice as slow, so only crowded points use it. It is still quadratic for a single shared point, and slower there than before #900.

## Results
On 20,000 rays from one point merging goes from 59 s to 6.8 s, and ordinary drawings take the same time; output was the same on 800 random drawings.

## Outcome
Open.
