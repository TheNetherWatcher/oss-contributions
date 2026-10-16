# fix(db): report compareOptions mismatch in orderBy index warning

- **Repo:** TanStack/db (3980★)
- **PR:** https://github.com/TanStack/db/pull/2193
- **Type:** bug
- **Status:** closed-unmerged
- **Opened:** 2026-10-16
- **Closed/merged:** 2026-10-17
- **Issue:** TanStack/db#2190
- **Diff:** +152 -7 in 4 files
- **Languages:** TypeScript

## What

Dev-only orderBy+limit index warning said an index was required even when it existed but compareOptions mismatched. Closed unmerged.

## How

In the dev-only block of order-by.ts, detects an index on the field with non-matching compareOptions and warns about the mismatch with a createIndex suggestion; tests and changeset added.
