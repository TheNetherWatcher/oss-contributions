# fix(ingestion): resolve imports of a package that is the repository root

- **Repo:** repowise-dev/repowise (8683★)
- **PR:** https://github.com/repowise-dev/repowise/pull/8208
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-24
- **Closed/merged:** -
- **Issue:** #8187
- **Diff:** +72 -2 in 2 files
- **Languages:** Python

## What

Imports by the package's own name were treated as third party when the repository root is the package.

## How

Resolves them against the root as a last step, taking the package name from the folder and dropping a -master or -main ending.

## Impact

New tests for the issue fail before and pass after. 10672 ingestion and provider tests pass.
