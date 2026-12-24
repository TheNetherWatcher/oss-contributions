# Fix ZPool hangs after an item's finalizer has ended

- **Repo:** zio/zio (4448★)
- **PR:** https://github.com/zio/zio/pull/11855
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-24
- **Closed/merged:** -
- **Issue:** #11849, #11851
- **Diff:** +61 -19 in 2 files
- **Languages:** Scala

## What

ZPool could hang: a get waiting while an item expired was never served, and a finalizer that died blocked shutdown.

## How

Invalidated and expired items share one method, which updates the pool state even if the finalizer dies.

## Impact

Three new tests fail before and pass after. ZPoolSpec and ZKeyedPoolSpec pass on the JVM. Scala.js and Native not run.
