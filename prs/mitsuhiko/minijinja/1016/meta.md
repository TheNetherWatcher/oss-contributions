# Speed up the title filter and string concatenation

- **Repo:** mitsuhiko/minijinja (2818★)
- **PR:** https://github.com/mitsuhiko/minijinja/pull/1016
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-07
- **Closed/merged:** 2026-11-07
- **Issue:** -
- **Diff:** +39 -4 in 5 files
- **Languages:** Markdown,Rust,txt

## What

minijinja's title filter pushed every character through the write!/format machinery into a zero-capacity String; the ~ operator always used format!.

## How

title pre-sizes the String, pushes ASCII via to_ascii_upper/lowercase and extends non-ASCII from to_uppercase(); string_concat gets a fast path when both operands are strings. CHANGELOG entry added.

## Impact

title ASCII 154 -> 49 µs (3.2x), non-ASCII 2.3x; ~ concat 1.6x. Old/new title output compared on 778k inputs (every codepoint to 0x30000 in 4 positions).
