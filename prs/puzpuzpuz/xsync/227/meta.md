# Keep zero value RBMutex readers off the fast path

- **Repo:** puzpuzpuz/xsync (1740★)
- **PR:** https://github.com/puzpuzpuz/xsync/pull/227
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-12-05
- **Closed/merged:** 2026-12-06
- **Issue:** https://github.com/puzpuzpuz/xsync/issues/225
- **Diff:** +70 -4 in 3 files
- **Languages:** Go

## What

A zero value RBMutex turned on reader bias without having reader slots, so every RLock allocated a 64-byte token, threw it away and still took the inner sync.RWMutex.

## How

Only enable the bias when slots exist (the fix the maintainer proposed in the issue), and return the token to the pool when every slot is contended. Docs now say a zero value behaves like sync.RWMutex.

## Impact

Zero value RLock+RUnlock: 1 alloc/op -> 0; single goroutine 17.2 -> 3.7 ns/op on M4 Pro; NewRBMutex benchmarks unchanged.
