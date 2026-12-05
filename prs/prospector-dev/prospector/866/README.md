# Support profiles in the `[tool.prospector]` table of pyproject.toml
prospector-dev/prospector · https://github.com/prospector-dev/prospector/pull/866 · feature · merged · opened 2026-11-22

## What we did
Prospector can read its profile from [tool.prospector] in pyproject.toml, with the same keys as a YAML profile and tool sections as sub-tables. pyproject.toml in the working directory is auto-loaded only if it has that table and no existing auto-loaded profile (.prospector.yaml, .landscape.yml, ...) exists. TOML goes through the existing profile loader unchanged, so inheritance, shorthands and merging work. .toml is treated as a full filename like .yml/.yaml, so --profile pyproject.toml and inherits: [pyproject.toml] work. Parsed with the toml package, already a runtime dependency. Parse errors now say TOML or YAML depending on the file. Docs updated.

## How we caught it
Requested in issue #376 (30 thumbs up; a maintainer said they would review and merge an implementation).

## Why this fix
Most wrapped tools already read pyproject.toml; prospector was the one still needing its own file. Profiles only: run options still come from setoptconf, which cannot read TOML yet.

## Results
New TestPyprojectProfile and config tests cover loading, inheritance, a pyproject.toml without the table, invalid TOML and precedence. Full suite 130 passed (test_total_errors fails the same on master locally, pylint-django missing). Checked end to end in a scratch project.

## Outcome
Merged on 2026-12-04.