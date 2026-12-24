# Fix ZPool hangs after an item's finalizer has ended
zio/zio · https://github.com/zio/zio/pull/11855 · bug · open · opened 2026-12-24

## What we did
ZPool could hang: a get waiting while an item expired was never served, and a finalizer that died blocked shutdown. Invalidated and expired items share one method, which updates the pool state even if the finalizer dies.

## How we caught it
Picked from the open issues and reproduced.

## Why this fix
Reuses the existing handling of invalidated items instead of adding a second path.

## Results
Three new tests fail before and pass after. ZPoolSpec and ZKeyedPoolSpec pass on the JVM. Scala.js and Native not run.

## Outcome
Open, awaiting review.
