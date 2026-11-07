# fix(db): report compareOptions mismatch in orderBy index warning
TanStack/db · https://github.com/TanStack/db/pull/2193 · bug fix (dev-only warning) · closed, not merged (superseded) · opened 2026-10-16

## What we did
When an `orderBy` plus `limit` query could not use an index, the dev-only warning always said the query "requires an index" and suggested `createIndex(...)`, even when that index already existed and was skipped only because its `compareOptions` (for example `nulls` or `stringSort`) differed from the query's. We changed the compiler so that, in the development-only block, it detects an existing field index with mismatched options and warns about the mismatch, suggesting `createIndex` with matching `compareOptions`. Otherwise the original message stays. Production builds are unaffected. We added the message to the dev-only messages fixture, a changeset, and two tests (the issue repro, and the unchanged no-index case).

## How we caught it
Issue #2190, filed by another user (Jaime02), with a repro. The fallback to loading all data was correct; only the message was misleading.

## Why this fix
Narrowest change: fix the diagnostic only, leave behaviour and production code untouched. Not recorded beyond that; from the PR, we did not change index selection.

## Outcome
Closed without merging. Maintainer KyleAMathews thanked us and said he fixed it in PR #2196 instead, which went further: it distinguishes missing index, option mismatch and unusable index, and also changes index selection so an unusable index cannot hide a usable one. The issue was resolved in @tanstack/db 0.15.1.
