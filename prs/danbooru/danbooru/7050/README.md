# Fix #7010: Comment sections are slow and huge for users who can edit comments
danbooru/danbooru · https://github.com/danbooru/danbooru/pull/7050 · performance · closed-unmerged · opened 2026-12-05

## What we did
Fetch the form on Edit via GET /comments/:id/edit.js (CSP nonce like related_tag.js); no-JS still links to the edit page.

## How we caught it
Issue #7010; measured page size in a test run with 400 comments.

## Why this fix
Lazy loading removes the duplicated editors without changing the edit flow for users.

## Results
New functional test (fails without controller change); comments system tests via Playwright; manual check of popup close and Cancel/Edit.

## Outcome
Closed without merging on 2026-12-07.
