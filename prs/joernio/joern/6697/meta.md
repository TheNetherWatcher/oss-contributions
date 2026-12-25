# [querydb] Match Runtime.exec calls in the Java call-to-exec query

- **Repo:** joernio/joern (3729★)
- **PR:** https://github.com/joernio/joern/pull/6697
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** #6695
- **Diff:** +39 -1 in 2 files
- **Languages:** Scala

## What

The query for calls to Runtime.exec in Java code never found anything.

## How

Selects the method by its full name instead of its short name.

## Impact

Calls to all overloads of Runtime.exec are reported.
