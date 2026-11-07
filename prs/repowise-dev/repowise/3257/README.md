# fix(core): classify test-helpers and test-utils directories as test support
repowise-dev/repowise · https://github.com/repowise-dev/repowise/pull/3257 · bug fix · merged · opened 2026-10-10, merged 2026-10-20

## What we did
Directories named `test-helpers`, `test_utils`, `testutil`, `test-support` and similar now count as test support wherever they sit, using the same joined-words check already used for `test-data` -> `testdata`. Bare `helpers`, `support`, `utils` and `testing` are unchanged. A directory with one of these names that is itself a package (it has a manifest such as `package.json`) stays production, because it ships. The traverser passes a cached probe for that check.

## How we caught it
Issue #3244, filed by a maintainer (RaghavChamadiya), not by us. It showed that files such as `ui/src/test-helpers/load-styles.ts` and `pkg/testutil/x.go` were classified as production, and it gave a repro fixture.

## Why this fix
The issue named the existing joined-words match as the precedent to follow, so we extended it instead of adding a new mechanism. The package-root exception exists because preact's `test-utils/` is a published package. We applied it only to the new words, so Go `testdata/` fixture modules with a `go.mod` stay support. The probe is cached and asked only about helper-named dirs, so ingestion does not pay for a full manifest scan. We ran a before/after check over shallow clones of gemini-cli, continue, syft, preact and react. gemini-cli's `packages/test-utils` has a `package.json` and stays production. One known miss is documented in a code comment: react-dom's `src/test-utils/` reads as support. Tests cover each spelling, the package-root cases, and the traverser fixture from the issue.

## Outcome
Merged after one approving review. The maintainer said the package-root exception keeps production code like `src/utils` out. They merged main into the branch and needed nothing more from us.
