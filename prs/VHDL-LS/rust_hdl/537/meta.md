# perf(vhdl_syntax): compare Latin-1 strings without allocating

- **Repo:** VHDL-LS/rust_hdl (517★)
- **PR:** https://github.com/VHDL-LS/rust_hdl/pull/537
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-21
- **Closed/merged:** 2026-11-21
- **Issue:** VHDL-LS/rust_hdl#429
- **Diff:** +121 -12 in 3 files
- **Languages:** Rust,TOML

## What

Comparing a Latin-1 string with a str converted the Latin-1 side to a String first, and eq_ignore_case lowercased both sides into new strings.

## How

Latin1Str == str walks the bytes and checks each Latin-1 byte against its UTF-8 encoding (plain byte compare plus ASCII check when lengths match); eq_ignore_case / neq_ignore_case lowercase byte by byte without allocating; Display / Debug use the existing to_str() Cow. Adds a latin1_cmp criterion bench.

## Impact

16-char identifiers: == str ASCII 47.6 -> 3.1 ns, non-ASCII 57.9 -> 9.3 ns, ASCII mismatch 55.6 -> 2.4 ns, eq_ignore_case ASCII 27.2 -> 2.5 ns, to_string ASCII 32.2 -> 17.4 ns. Exhaustive checks over all 256 Latin-1 bytes against the old behaviour; cargo test, clippy -D warnings and fmt --check pass.
