# fix(filters): don't indent blank CRLF lines in indent

- **Repo:** mitsuhiko/minijinja (2818★)
- **PR:** https://github.com/mitsuhiko/minijinja/pull/972
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-16
- **Closed/merged:** 2026-10-21
- **Issue:** mitsuhiko/minijinja#971
- **Diff:** +11 -3 in 5 files
- **Languages:** Rust,Go

## What

indent filter indented blank lines in CRLF text even with blank=false.

## How

Rust filter and Go port treat a lone \r as a blank line and keep it; new template cases, updated snapshot and changelog.
