# [querydb] Fix false results of the Java certificate check query

- **Repo:** joernio/joern (3729★)
- **PR:** https://github.com/joernio/joern/pull/6698
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** #6696
- **Diff:** +74 -7 in 2 files
- **Languages:** Scala

## What

The Java certificate check query missed void checks and Socket overloads, and reported checks that always return false.

## How

Keeps all signatures, examines the first node of a method, and only accepts a plain return in void methods.

## Impact

Void checks that only return are found, and `return false` is no longer reported.
