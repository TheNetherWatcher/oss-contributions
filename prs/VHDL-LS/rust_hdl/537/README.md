# perf(vhdl_syntax): compare Latin-1 strings without allocating
VHDL-LS/rust_hdl · https://github.com/VHDL-LS/rust_hdl/pull/537 · performance · merged · opened 2026-11-21

## What we did
Comparing a Latin-1 string with a str converted the Latin-1 side to a String first, and eq_ignore_case lowercased both sides into new strings. Latin1Str == str walks the bytes and checks each Latin-1 byte against its UTF-8 encoding (plain byte compare plus ASCII check when lengths match); eq_ignore_case / neq_ignore_case lowercase byte by byte without allocating; Display / Debug use the existing to_str() Cow. Adds a latin1_cmp criterion bench.

## How we caught it
Taken from a maintainer-filed performance issue (#429) on Latin-1 string comparison.

## Why this fix
No public API changes. to_str() already returned a Cow, so the issue's second point was mostly covered; this PR makes formatting use it.

## Results
16-char identifiers: == str ASCII 47.6 -> 3.1 ns, non-ASCII 57.9 -> 9.3 ns, ASCII mismatch 55.6 -> 2.4 ns, eq_ignore_case ASCII 27.2 -> 2.5 ns, to_string ASCII 32.2 -> 17.4 ns. Exhaustive checks over all 256 Latin-1 bytes against the old behaviour; cargo test, clippy -D warnings and fmt --check pass.

## Outcome
Merged 2026-11-21.
