# triton: a reassigned tile replaces the old one

- **Repo:** Zaneham/Booth (1762★)
- **PR:** https://github.com/Zaneham/Booth/pull/243
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-21
- **Closed/merged:** -
- **Issue:** Zaneham/Booth#187
- **Diff:** +203 -29 in 5 files
- **Languages:** C

## What

In the Triton frontend, assigning a tile to a name again was ignored, so `acc = acc + tl.dot(a, b)` stored zeros and `acc * 2.0` multiplied an address.

## How

A reassignment updates the original binding, fill tiles are read by value, and accumulators that start from a fill carry through loops. Other loop-carried tiles are refused.

## Impact

Two new tests fail before the fix and pass after, on an x86 build under Rosetta. GPU backends were compiled but not run.
