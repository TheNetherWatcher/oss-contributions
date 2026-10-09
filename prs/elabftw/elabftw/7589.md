# feat: steps: jump from a step to its link in the main text

- **Repo:** elabftw/elabftw (1480★)
- **PR:** https://github.com/elabftw/elabftw/pull/7589
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-10-09
- **Closed/merged:** 2026-10-18
- **Issue:** elabftw/elabftw#7483
- **Diff:** +62 -7 in 4 files
- **Languages:** TypeScript, HTML

## What

Steps linked from the main text had no way to jump back from the step list to the link.

## How

In view mode, a linked step gets a button that expands main text if collapsed, opens surrounding accordions and scrolls the link to the middle; templates + view.ts, Cypress test.
