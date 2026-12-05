# Support profiles in the `[tool.prospector]` table of pyproject.toml

- **Repo:** prospector-dev/prospector (2084★)
- **PR:** https://github.com/prospector-dev/prospector/pull/866
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-11-22
- **Closed/merged:** 2026-12-04
- **Issue:** prospector-dev/prospector#376
- **Diff:** +196 -10 in 11 files
- **Languages:** Python

## What

Prospector can read its profile from [tool.prospector] in pyproject.toml, with the same keys as a YAML profile and tool sections as sub-tables. pyproject.toml in the working directory is auto-loaded only if it has that table and no existing auto-loaded profile (.prospector.yaml, .landscape.yml, ...) exists.

## How

TOML goes through the existing profile loader unchanged, so inheritance, shorthands and merging work. .toml is treated as a full filename like .yml/.yaml, so --profile pyproject.toml and inherits: [pyproject.toml] work. Parsed with the toml package, already a runtime dependency. Parse errors now say TOML or YAML depending on the file. Docs updated.

## Impact

New TestPyprojectProfile and config tests cover loading, inheritance, a pyproject.toml without the table, invalid TOML and precedence. Full suite 130 passed (test_total_errors fails the same on master locally, pylint-django missing). Checked end to end in a scratch project.
