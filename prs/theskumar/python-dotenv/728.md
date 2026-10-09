# fix: don't let a variable without a value mask the environment in expansion

- **Repo:** theskumar/python-dotenv (8917★)
- **PR:** https://github.com/theskumar/python-dotenv/pull/728
- **Type:** bug
- **Status:** open
- **Opened:** 2026-10-09
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +26 -2 in 3 files
- **Languages:** Python

## What

A bare `FOO` line (value None) hid the environment's FOO when a later line referenced ${FOO}, expanding to empty string.

## How

In resolve_variables (main.py), valueless variables no longer put None into the expansion mapping so env value is used; tests added.
