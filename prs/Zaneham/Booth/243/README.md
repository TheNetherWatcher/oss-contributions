# triton: a reassigned tile replaces the old one
Zaneham/Booth · https://github.com/Zaneham/Booth/pull/243 · bug · open · opened 2026-12-21

## What we did
In the Triton frontend, assigning a tile to a name again was ignored, so `acc = acc + tl.dot(a, b)` stored zeros and `acc * 2.0` multiplied an address. A reassignment updates the original binding, fill tiles are read by value, and accumulators that start from a fill carry through loops. Other loop-carried tiles are refused.

## How we caught it
Open bug filed by the maintainer; nobody had claimed it.

## Why this fix
Refusing the cases that can't be carried yet is safer than the wrong values they gave before.

## Results
Two new tests fail before the fix and pass after, on an x86 build under Rosetta. GPU backends were compiled but not run.

## Outcome
Open, awaiting review.
