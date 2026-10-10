# fix(core): classify test-helpers and test-utils directories as test support

- **Repo:** repowise-dev/repowise (8084★)
- **PR:** https://github.com/repowise-dev/repowise/pull/3257
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-10
- **Closed/merged:** 2026-10-20
- **Issue:** -
- **Diff:** +145 -6 in 4 files
- **Languages:** Python

## What

Directories like test-helpers, test_utils, test-support were not classified as test support.

## How

Extends joined-words check in test_paths.py/traverser.py to those names, with a package_root probe so directories that are real packages stay production; tests added.
