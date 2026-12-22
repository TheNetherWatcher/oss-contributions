# Let ArrowLeft leave a checkbox item's note line
vslinko/obsidian-outliner · https://github.com/vslinko/obsidian-outliner/pull/653 · bug · merged · opened 2026-11-27

## What we did
One-line change in the note-line boundary check so the checkbox width only applies to the item's first line, plus unit tests and two integration spec scenarios.

## How we caught it
Issue #624, confirmed by the owner. First unit test passed on main too: the shared `makeSettings()` mock sets a stale `stickCursor` key, so the parser dropped checkboxes. Setting `keepCursorWithinContent` like other tests do made it fail on main as expected.

## Outcome
Merged on 2026-12-13.
