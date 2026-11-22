# feat: add `powmod` for modular exponentiation
josdejong/mathjs · https://github.com/josdejong/mathjs/pull/3835 · feature · open · opened 2026-11-22

## What we did
Adds powmod(b, e, m), computing b^e mod m by square-and-multiply without building the full power. Supports number, bigint and BigNumber, uses the same sign rule as mod, and a negative exponent uses the modular inverse (throws if none). One bigint core does the work for every type, with a native fast path for number moduli up to 94906266. Registered in factoriesAny and factoriesNumber; embedded docs, TypeScript declarations with type tests and a HISTORY entry added. Meant to land before #3831 so isPrime can build on it.

## How we caught it
Self-filed: issue #3836 (the powmod part of #2734), then this PR. Currently a draft, under revision after review.

## Why this fix
Square-and-multiply with reduction at each step keeps intermediate values small; converting BigNumber to bigint avoids raising Decimal precision.

## Results
Unit tests cover edge cases, the native/bigint switch-over up to MAX_SAFE_INTEGER, huge exponents checked with Fermat's little theorem, and randomized comparison against a full-power bigint reference (2000 number cases, 500 up to 200-bit). npm test, test:types, test:generated, test:node and build pass.

## Outcome
Open, awaiting review (draft, under revision after review).
