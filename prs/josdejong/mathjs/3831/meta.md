# perf: use Miller-Rabin for large bigints in isPrime

- **Repo:** josdejong/mathjs (15108★)
- **PR:** https://github.com/josdejong/mathjs/pull/3831
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-21
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +62 -3 in 2 files
- **Languages:** JavaScript

## What

isPrime on bigint inputs around 2^60 took most of a second, 2^64 about 20 s, and 2^89 - 1 did not finish.

## How

Below 2^32 trial division is unchanged; above it, deterministic Miller-Rabin with the same bases as the BigNumber path (2..41 below 3317044064679887385961981, otherwise 2..floor(2 ln(n)^2)) using a small native-bigint modPow.

## Impact

2^61 - 1: 639 ms -> 0.06 ms; 2^64 - 59: 22.6 s -> 0.08 ms; 2^89 - 1: did not finish -> ~120 ms. No mismatches against the old code on 200k values near 2^32, 3000 random odd values below 2^48, and against the number signature on 3000 values below 2^53; known strong pseudoprimes return false.
