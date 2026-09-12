# AI SPAM

- **Repo:** refined-github/refined-github (32452★)
- **PR:** https://github.com/refined-github/refined-github/pull/10083
- **Type:** bug
- **Status:** closed-unmerged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** refined-github/refined-github#10071
- **Diff:** +21 -3 in 1 files
- **Languages:** TypeScript

## What

The portal action behind tool-tip threw 'element was not added to the document in time' when the node was attached asynchronously. Closed unmerged (maintainers labelled it AI spam).

## How

Waits one extra animation frame before treating a disconnected node as failure, and guards move() against the action being destroyed meanwhile (source/helpers/portal.ts).
