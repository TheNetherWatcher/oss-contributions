# Fix match_rating_codex keeping spaces and truncating non-ASCII names

- **Repo:** jamesturk/jellyfish (2.2k★)
- **PR:** https://github.com/jamesturk/jellyfish/pull/251
- **Type:** bug
- **Status:** open
- **Opened:** 2026-11-14
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +21 -15 in 3 files
- **Languages:** Rust

## What

The Rust match_rating_codex kept spaces in the codex (operator precedence let the space check guard only the first branch) and measured the 6-letter limit in bytes, so short non-ASCII codexes were truncated and letters duplicated ("Mary Ann" -> "MRY N", "ÅBÇDÖ" -> "ÅBÇÇDÖ").

## How

Spaces are filtered out of the grapheme list before building the codex, the codex is kept as graphemes and truncated by count, and match_rating_comparison uses character counts. Matches the pure-Python implementation.

## Impact

Codexes and comparisons for multi-word and non-ASCII names now match the Python implementation; new CSV rows fail on main and pass with the fix; cargo test and pytest pass.
