# fix(providers): validate suggestion line ranges in Gerrit, Gitea and CodeCommit

- **Repo:** The-PR-Agent/pr-agent (15343★)
- **PR:** https://github.com/The-PR-Agent/pr-agent/pull/4520
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-30
- **Closed/merged:** 2026-10-31
- **Issue:** The-PR-Agent/pr-agent#4514
- **Diff:** +116 -4 in 8 files
- **Languages:** Python

## What

Gerrit could corrupt files with inverted suggestion ranges (repeating lines); Gitea/CodeCommit published suggestions with invalid ranges; start lines below 1 were accepted.

## How

_is_valid_code_suggestion now rejects start < 1; Gerrit, Gitea and CodeCommit run the check before publishing and skip invalid suggestions; tests added.
