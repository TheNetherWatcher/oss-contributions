# fix: use distinct Miller-Rabin bases for large BigNumbers in isPrime
josdejong/mathjs · https://github.com/josdejong/mathjs/pull/3830 · bug · closed-unmerged · opened 2026-11-21

## What we did
For n >= 3317044064679887385961981, isPrime's loop that builds the Miller-Rabin bases pushed max on every iteration instead of i, so all rounds used the same base and some composites came back as prime. Pushes i, giving distinct bases. Regression test added.

## How we caught it
Self-filed: we found it while reading the code, opened issue #3829 with a reproduction, then sent this PR against it.

## Why this fix
Distinct bases are what makes the Miller-Rabin rounds independent.

## Results
isPrime(bignumber('83663917427990661188781511')) (= 6467763037867 x 12935526075733) now returns false (was true); 2^89 - 1 still returns true. The test fails on develop and passes with the change; lint passes.

## Outcome
Closed without merging on 2026-12-10.
