# Fix match_rating_codex keeping spaces and truncating non-ASCII names
jamesturk/jellyfish · https://github.com/jamesturk/jellyfish/pull/251 · bug · open · opened 2026-11-14

## What we did
The Rust match_rating_codex kept spaces in the codex (operator precedence let the space check guard only the first branch) and measured the 6-letter limit in bytes, so short non-ASCII codexes were truncated and letters duplicated ("Mary Ann" -> "MRY N", "ÅBÇDÖ" -> "ÅBÇÇDÖ"). Spaces are filtered out of the grapheme list before building the codex, the codex is kept as graphemes and truncated by count, and match_rating_comparison uses character counts. Matches the pure-Python implementation.

## How we caught it
Self-directed source scout of small utility libraries; found by reading match_rating.rs, then reproduced against jellyfish 1.3.0 from PyPI and compared with the Python implementation.

## Why this fix
The Python version already strips spaces (PR #158) and counts characters, so the Rust side was the odd one out. Filtering before the loop also makes the first-letter check line up with the first real letter. Earlier space-only PRs #249/#250 were closed by their author unreviewed.

## Results
Codexes and comparisons for multi-word and non-ASCII names now match the Python implementation; new CSV rows fail on main and pass with the fix; cargo test and pytest pass.

## Outcome
Open, awaiting review.
