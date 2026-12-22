# Let ArrowLeft leave a checkbox item's note line

- **Repo:** vslinko/obsidian-outliner (1379★)
- **PR:** https://github.com/vslinko/obsidian-outliner/pull/653
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-11-27
- **Closed/merged:** 2026-12-13
- **Issue:** https://github.com/vslinko/obsidian-outliner/issues/624
- **Diff:** small, 3 files
- **Languages:** TypeScript

## What

ArrowLeft at the start of a checkbox item's note line got stuck instead of moving to the end of the task line.

## How

The boundary check added the checkbox length to every line of the item; now only the first line gets it.

## Impact

Cursor crosses from note line to task line for checked and unchecked items. Unit tests fail on main, pass with fix; specs added but not run locally (no isolated Obsidian).
