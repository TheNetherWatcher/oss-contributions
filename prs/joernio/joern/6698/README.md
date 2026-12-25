# [querydb] Fix false results of the Java certificate check query
joernio/joern · https://github.com/joernio/joern/pull/6698 · bug · open · opened 2026-12-25

## What we did
The Java certificate check query missed void checks and Socket overloads, and reported checks that always return false. Keeps all signatures, examines the first node of a method, and only accepts a plain return in void methods.

## How we caught it
Issue #6696.

## Why this fix
It fixes the three causes in the existing query. `return true` was only found through one of the bugs, so it is now matched explicitly.

## Results
Void checks that only return are found, and `return false` is no longer reported.

## Outcome
Open.
