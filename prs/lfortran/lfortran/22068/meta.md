# fix: make compile time linear in the number of warnings

- **Repo:** lfortran/lfortran (1280★)
- **PR:** https://github.com/lfortran/lfortran/pull/22068
- **Type:** perf
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** #13138
- **Diff:** +201 -49 in 3 files
- **Languages:** C++

## What

Compiling a file with thousands of warnings took many seconds, and doubling the warnings quadrupled the time.

## How

Each source file is read once when messages are shown, and the checker looks only at new messages for errors.

## Impact

8,000 warnings: 9.25 s to 0.28 s, with the same messages. Unit, reference and integration suites pass.
