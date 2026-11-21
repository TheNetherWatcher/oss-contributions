# perf: use Miller-Rabin for large bigints in isPrime
josdejong/mathjs · https://github.com/josdejong/mathjs/pull/3831 · performance · open · opened 2026-11-21

## What we did
isPrime on bigint inputs around 2^60 took most of a second, 2^64 about 20 s, and 2^89 - 1 did not finish. Below 2^32 trial division is unchanged; above it, deterministic Miller-Rabin with the same bases as the BigNumber path (2..41 below 3317044064679887385961981, otherwise 2..floor(2 ln(n)^2)) using a small native-bigint modPow.

## How we caught it
Found by reading isPrime: the bigint signature used O(sqrt n) trial division while the BigNumber signature already used Miller-Rabin. No issue filed.

## Why this fix
It brings the bigint signature in line with the BigNumber one. Independent of #3830, which fixes the BigNumber bases loop in a different part of the same file.

## Results
2^61 - 1: 639 ms -> 0.06 ms; 2^64 - 59: 22.6 s -> 0.08 ms; 2^89 - 1: did not finish -> ~120 ms. No mismatches against the old code on 200k values near 2^32, 3000 random odd values below 2^48, and against the number signature on 3000 values below 2^53; known strong pseudoprimes return false.

## Outcome
Open, awaiting review.
