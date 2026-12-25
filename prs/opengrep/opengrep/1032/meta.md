# rules: an unknown option is skipped with a warning

- **Repo:** opengrep/opengrep (3554★)
- **PR:** https://github.com/opengrep/opengrep/pull/1032
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** #989
- **Diff:** +213 -16 in 13 files
- **Languages:** OCaml

## What

A typo or a wrong value in a rule's options crashed the whole scan with an unreadable error.

## How

Each option is read on its own: an unknown one is skipped with a warning, a wrong value is reported.

## Impact

The warning gives the option and the rule, the error also the file and the line. All 8,840 selected tests succeed.
