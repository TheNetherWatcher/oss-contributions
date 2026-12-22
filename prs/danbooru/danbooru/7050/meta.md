# Fix #7010: Comment sections are slow and huge for users who can edit comments

- **Repo:** danbooru/danbooru (2953★)
- **PR:** https://github.com/danbooru/danbooru/pull/7050
- **Type:** performance
- **Status:** closed-unmerged
- **Opened:** 2026-12-05
- **Closed/merged:** 2026-12-07
- **Issue:** https://github.com/danbooru/danbooru/issues/7010
- **Diff:** +25 -6 in 5 files
- **Languages:** Ruby, ERB, JavaScript

## What

Every editable comment rendered a hidden edit form with a full DText editor, bloating pages for moderators.

## How

Fetch the form on Edit via GET /comments/:id/edit.js (CSP nonce like related_tag.js); no-JS still links to the edit page.

## Impact

400-comment post as moderator: HTML 7.1 MB -> 2.3 MB.
