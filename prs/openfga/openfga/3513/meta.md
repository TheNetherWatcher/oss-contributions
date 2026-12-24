# fix(postgres): read by a list of users unprepared to avoid a slow generic plan

- **Repo:** openfga/openfga (6328★)
- **PR:** https://github.com/openfga/openfga/pull/3513
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-24
- **Closed/merged:** -
- **Issue:** #3506
- **Diff:** +116 -1 in 4 files
- **Languages:** Go

## What

Postgres could switch the lookup by a list of users to a generic plan that reads every tuple of the type and relation.

## How

Runs lookups by more than one user unprepared when pgx's default statement cache is in use.

## Impact

ListObjects with 40,000 objects: 11-12.7 s to 0.20-0.25 s. The new test fails without the fix.
