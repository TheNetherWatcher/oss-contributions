# Reset $_SESSION after session_unset()
vimeo/psalm · https://github.com/vimeo/psalm/pull/12087 · bug fix / analysis improvement · merged · 2026-10-07 (opened 2026-10-02)

## What we did
Psalm now treats `session_unset()` like `$_SESSION = []`. It drops any narrowed `$_SESSION[...]` entries and sets the variable to an empty array. Reading a key you just set and then cleared is now flagged as `EmptyArrayAccess`.

## How we caught it
We picked up an existing issue, #9198, filed in January 2023 by Kamil Tekiela (not us). His psalm.dev snippet showed that `$_SESSION = []` followed by a key read errors, while `session_unset()` followed by the same read does not.

## Why this fix
- The change is 8 lines in `NamedFunctionCallHandler`, next to the `extract()`/`compact()` handling that already updates the context there. It removes `$_SESSION` from the context and sets it to the empty array type.
- The PR description says we chose this over a return type provider and offered to move it if the maintainers preferred. No reviewer asked for that.
- Maintainer feedback on the issue (orklah, 2023): he called this a niche use case. Psalm only catches it within one scope, and he suggested a ReturnTypeProvider. The PR notes that choice openly.
- Tests: a valid case asserting `$session===` is `array<never, never>`, and an invalid case expecting `EmptyArrayAccess`, both in `SuperGlobalsTest`.

## Outcome
Merged five days after opening, with no review comments recorded on the PR.
