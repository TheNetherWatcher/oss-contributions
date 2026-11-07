# bug/minor: profile: make attachments filters work
elabftw/elabftw · https://github.com/elabftw/elabftw/pull/7640 · bug fix (web UI) · closed, unmerged · opened 2026-10-22, closed 2026-10-28

## What we did
We moved the filter actions on the My Profile → Attachments tab (state, order by, sort, results per page) from the individual `<option>` elements onto the `<select>` elements. A new delegated `change` listener in `common.ts` runs the action named in `data-change-action`, sharing dispatch code with the click listener. We also dropped the per-option actions on the shared state select, and added a Cypress test that picks a state and sort and checks the query string, including that clearing the state removes it.

## How we caught it
Issue #7604, filed by another user (mextern): the filters on the Attachments tab did nothing, so archived and deleted attachments could not be reached. Our diagnosis, from the PR text: Chromium does not fire `click` on options of a dropdown select, so the click listener never saw them.

## Why this fix
The root cause was the event type, not the individual handlers, so listening for `change` on the select fixes all four filters at once. Options still carry plain values. Not recorded whether other approaches were tried. Review feedback: the maintainer (NicolasCARPi) asked to remove a redundant `console.error` line in the error handler, since `notify.error()` already logs. An automated reviewer also flagged that "Show all" submits the initial attachment count rather than an unlimited value. We could not run the Cypress suite locally (no Docker stack), so the new test was unverified before CI.

## Outcome
Closed without merging. The maintainer said the section will be reworked completely with an ag-grid table instead of patching the existing code (also stated on the issue), and thanked us for the contribution.
