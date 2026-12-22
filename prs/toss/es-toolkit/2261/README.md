# fix[compat/get, has, hasIn, unset, omit]: treat leading/trailing dots as deep paths
toss/es-toolkit · https://github.com/toss/es-toolkit/pull/2261 · bug · merged · opened 2026-12-11

## What we did
isDeepKey rejected 'a.' and '.a' (added in #1621), so get/has/hasIn/unset/omit/property looked them up as literal keys, while toPath (since #1778) splits them into an empty-string segment like lodash. isDeepKey now rejects only ''; the #1621 bracket checks stay.

## How we caught it
Self-sourced reading src/compat/_internal; a lodash-vs-es-toolkit comparison over edge-dot paths showed 24 differences across six functions, 0 after.

## Why this fix
Smallest change: one condition, existing literal-key-first checks in each caller keep `{ 'a.': x }` lookups working. Compat only accepts lodash-parity fixes, so a PR without an issue fits the repo's rules.

## Outcome
Merged on 2026-12-13.
