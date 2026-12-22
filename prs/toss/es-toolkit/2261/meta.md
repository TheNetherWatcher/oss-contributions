# fix[compat/get, has, hasIn, unset, omit]: treat leading/trailing dots as deep paths

- **Repo:** toss/es-toolkit (11409★)
- **PR:** https://github.com/toss/es-toolkit/pull/2261
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-12-11
- **Closed/merged:** 2026-12-13
- **Issue:** -
- **Diff:** +36 -5 in 7 files
- **Languages:** TypeScript

## What

#1621 made isDeepKey reject keys starting/ending with a dot, while #1778 made toPath split them into an empty-string segment like lodash. get/has/hasIn/unset/omit/property treated 'a.' as a literal key and diverged from lodash (and from compat set).

## How

isDeepKey rejects only the empty string; #1621's bracket checks kept. Tests in five specs fail before the change.

## Impact

Zero differences vs lodash across six functions on edge-dot paths (24 before). No measurable perf change on get/has.
