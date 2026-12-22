# fix: use distinct Miller-Rabin bases for large BigNumbers in isPrime

- **Repo:** josdejong/mathjs (15108★)
- **PR:** https://github.com/josdejong/mathjs/pull/3830
- **Type:** bug
- **Status:** closed-unmerged
- **Opened:** 2026-11-21
- **Closed/merged:** 2026-12-10
- **Issue:** josdejong/mathjs#3829
- **Diff:** +6 -1 in 2 files
- **Languages:** JavaScript

## What

For n >= 3317044064679887385961981, isPrime's loop that builds the Miller-Rabin bases pushed max on every iteration instead of i, so all rounds used the same base and some composites came back as prime.

## How

Pushes i, giving distinct bases. Regression test added.

## Impact

isPrime(bignumber('83663917427990661188781511')) (= 6467763037867 x 12935526075733) now returns false (was true); 2^89 - 1 still returns true. The test fails on develop and passes with the change; lint passes.
