# fix(memory): keep errors and deleters inside array literals

- **Repo:** carp-lang/Carp (6140★)
- **PR:** https://github.com/carp-lang/Carp/pull/1639
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** #1619
- **Diff:** +36 -8 in 6 files
- **Languages:** Haskell

## What

The compiler ignored memory errors inside array literals, so some programs freed memory twice or leaked it.

## How

The memory pass keeps the errors and the clean-up code of the elements.

## Impact

The double free from the issue is now a compile error, and the leak is gone. The full test suite passes.
