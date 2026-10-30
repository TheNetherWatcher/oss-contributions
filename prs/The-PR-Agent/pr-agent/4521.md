# refactor(providers): share the get_languages percentage helper

- **Repo:** The-PR-Agent/pr-agent (15343★)
- **PR:** https://github.com/The-PR-Agent/pr-agent/pull/4521
- **Type:** refactor
- **Status:** merged
- **Opened:** 2026-10-30
- **Closed/merged:** 2026-10-30
- **Issue:** The-PR-Agent/pr-agent#4513
- **Diff:** +60 -114 in 8 files
- **Languages:** Python

## What

Six git providers duplicated get_languages percentage logic.

## How

Adds GitProvider._language_percentages(paths); each provider passes only its path source.
