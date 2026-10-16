# fix(init): don't say Codex was not installed when the hook was not checked

- **Repo:** rtk-ai/rtk (85773★)
- **PR:** https://github.com/rtk-ai/rtk/pull/4601
- **Type:** bug
- **Status:** open
- **Opened:** 2026-10-16
- **Closed/merged:** -
- **Issue:** rtk-ai/rtk#4589
- **Diff:** +17 -3 in 1 files
- **Languages:** Rust

## What

Codex uninstall report said 'not installed' even when the hook file was not checked, contradicting the output below it.

## How

In codex_uninstall_report, when the containment guard refused hooks.json and nothing was removed, header becomes 'RTK removed nothing for Codex CLI'; unchanged otherwise.
