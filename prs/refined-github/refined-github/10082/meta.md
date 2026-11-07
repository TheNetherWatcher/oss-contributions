# AI SPAM

- **Repo:** refined-github/refined-github (32452★)
- **PR:** https://github.com/refined-github/refined-github/pull/10082
- **Type:** bug
- **Status:** closed-unmerged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** refined-github/refined-github#10081
- **Diff:** +2 -2 in 1 files
- **Languages:** TypeScript

## What

mark-pinned stopped highlighting pinned issues because GitHub now renders relative hrefs.

## How

Switches the selector from exact absolute href match to ends-with match on issueLink.pathname (href$=). Closed within seconds, titled 'AI SPAM'.
