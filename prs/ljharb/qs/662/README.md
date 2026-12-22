# [Perf] `utils`: `encode`: copy the leading run of unreserved characters as-is
ljharb/qs · https://github.com/ljharb/qs/pull/662 · performance · merged · opened 2026-12-05

## What we did
Copy the leading [A-Za-z0-9_.-] run as-is (char loop up to 32 chars, regex beyond), early return when it is the whole string; rest goes through the existing loop.

## How we caught it
Self-sourced while reading qs stringify; filed #648 first, ljharb OK'd a PR and asked for repo benchmarks.

## Why this fix
Keeps every format's special cases (~*()) on the old path and leaves iso-8859-1 untouched, so behaviour is provably the same.

## Results
npm run benchmark in both orders plus an A/A run; equivalence tests for every ASCII char per format, long strings and a surrogate pair across the 1024 chunk boundary.

## Outcome
Merged on 2026-12-08.
