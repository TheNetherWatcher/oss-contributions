# fix(init): don't say Codex was not installed when the hook was not checked
rtk-ai/rtk · https://github.com/rtk-ai/rtk/pull/4601 · bug fix (messaging) · open · 2026-10-16

## What we did
When the containment guard refuses `.codex/hooks.json` and nothing else was removed, `rtk init --codex --uninstall` now opens with "RTK removed nothing for Codex CLI". Before, it said "RTK was not installed for Codex CLI (nothing to remove)". The plain "not installed" header stays when the hook was actually checked.

## How we caught it
Issue #4589, filed by another user (KuSh). It had a shell repro: a symlinked `.codex` pointing outside the project. The first output line said there was nothing to do, and the next lines said the hook might still be registered.

## Why this fix
The bug was that the header contradicted the "Not checked" block under it. We fixed the header in `codex_uninstall_report` and did nothing else. We deliberately left the exit code alone, since that is tracked separately in #4164 and #4463. We updated `test_the_uninstall_report_carries_a_hook_it_did_not_check`. It now asserts the new header, that "not installed" is absent when the hook was not checked, and that the clean case keeps the old header. We also ran the issue's repro with the built binary and got the new header. fmt, clippy and the full tests passed.

## Outcome
Open. The CLA check passed and an automated triage bot rated it low-risk bug-fix. No maintainer review is recorded yet.
