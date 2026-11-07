# Docs: mention that findUnusedCode is on by default in v6

- **Repo:** vimeo/psalm (5911★)
- **PR:** https://github.com/vimeo/psalm/pull/12085
- **Type:** docs
- **Status:** merged
- **Opened:** 2026-10-02
- **Closed/merged:** 2026-10-07
- **Issue:** vimeo/psalm#11200
- **Diff:** +6 -3 in 2 files
- **Languages:** Markdown, PHP

## What

Docs didn't make clear findUnusedCode is on by default since v6.

## How

Adds a note to configuration.md with how to disable, documents defaults for findUnusedBaselineEntry/findUnusedIssueHandlerSuppression, and mentions default in --find-unused-code help text.
