# Write ESC as \^[ instead of the TOML 1.1-only \e escape

- **Repo:** python-poetry/tomlkit (867★)
- **PR:** https://github.com/python-poetry/tomlkit/pull/641
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-09
- **Closed/merged:** 2026-10-12
- **Issue:** -
- **Diff:** +33 -1 in 2 files
- **Languages:** Python

## What

dumps() wrote ESC as \e, which is TOML 1.1-only, so output could not be read by TOML 1.0 parsers like tomllib.

## How

Excludes e from the encode escape table in tomlkit/_utils.py so ESC is written as \^[ (valid in 1.0 and 1.1); parser still accepts \e; tests added.
