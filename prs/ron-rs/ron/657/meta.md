# Write runs of plain ASCII at once when escaping strings

- **Repo:** ron-rs/ron (4061★)
- **PR:** https://github.com/ron-rs/ron/pull/657
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-07
- **Closed/merged:** 2026-11-08
- **Issue:** -
- **Diff:** +49 -2 in 3 files
- **Languages:** Markdown,Rust

## What

ron's serializer escaped strings one character at a time, even across long runs needing no escaping.

## How

serialize_escaped_str now scans for runs of plain ASCII and writes each run with a single write_str, falling back to per-character escaping only where needed. CHANGELOG entry added. Notes open #554 touches the same function but only wraps it.

## Impact

20k structs compact 11.2 -> 5.3 ms (2.1x), pretty 1.8x, escape-heavy strings 1.8x.
