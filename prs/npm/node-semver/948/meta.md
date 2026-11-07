# fix: parse each version once in sort and rsort

- **Repo:** npm/node-semver (5473★)
- **PR:** https://github.com/npm/node-semver/pull/948
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-06
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +70 -4 in 4 files
- **Languages:** JavaScript

## What

sort/rsort re-parsed versions ~2n log n times via compareBuild.

## How

Per-call Map caches the parsed SemVer for each element; output and errors unchanged.

## Impact

3.4x (n=10) to 7.3x (n=500) faster
