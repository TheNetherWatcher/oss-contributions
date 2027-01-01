# fix(hooks-adapter): do not crash when a handler exits before reading the event

- **Repo:** a5c-ai/babysitter (1983★)
- **PR:** https://github.com/a5c-ai/babysitter/pull/2138
- **Type:** bug
- **Status:** open
- **Opened:** 2027-01-01
- **Closed/merged:** -
- **Issue:** #2122
- **Diff:** +75 -0 in 3 files
- **Languages:** TypeScript

## What

A hook handler that exited without reading its input crashed the whole hook process when the event was large.

## How

Ignore write errors that only mean the handler is gone, and report any other as a handler error.

## Impact

The reproduction from the issue crashes the old code and passes now.
