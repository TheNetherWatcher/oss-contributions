# Compose: a resized frame composes the story only from the text that reaches it

- **Repo:** storytold/designcraft (5660★)
- **PR:** https://github.com/storytold/designcraft/pull/5058
- **Type:** perf
- **Status:** open
- **Opened:** 2026-12-26
- **Closed/merged:** -
- **Issue:** #5043
- **Diff:** +242 -34 in 6 files
- **Languages:** Rust

## What

Resizing one frame of a long linked story laid out the whole story again, even when only the last page could change.

## How

Layout restarts at the text that reaches the resized frame, and stops early when the rest falls back into place.

## Impact

124 pages, last frame: 192 ms to 10 ms; a middle frame: 192 ms to 104 ms; the first frame is unchanged. All 886 layout tests pass.
