# bug/minor: profile: make attachments filters work

- **Repo:** elabftw/elabftw (1480★)
- **PR:** https://github.com/elabftw/elabftw/pull/7640
- **Type:** bug
- **Status:** closed-unmerged
- **Opened:** 2026-10-22
- **Closed/merged:** 2026-10-28
- **Issue:** elabftw/elabftw#7604
- **Diff:** +48 -24 in 4 files
- **Languages:** TypeScript,HTML

## What

Attachment filters (state, order, sort, limit) on My Profile did nothing in Chromium because option elements do not fire click. Closed unmerged.

## How

Adds a change listener in common.ts running data-change-action via shared runAction(); profile.html selects use insert-param-and-reload; Cypress test added.
