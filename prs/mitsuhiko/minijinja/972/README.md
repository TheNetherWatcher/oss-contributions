# fix(filters): don't indent blank CRLF lines in indent
mitsuhiko/minijinja · https://github.com/mitsuhiko/minijinja/pull/972 · bug fix · merged · opened 2026-10-16, merged 2026-10-21

## What we did
The `indent` filter now treats a lone `"\r"` as a blank line, in both the Rust implementation and the Go port. With `blank=false` the line is left alone and keeps its `\r`. `{{ "foo\r\n\r\nbar"|indent(2) }}` now gives `"foo\r\n\r\n  bar"`. With `blank=true` the line is still indented.

## How we caught it
Self-sourced. We filed issue #971 ourselves after noticing the behavior. The filter splits on `\n` only, so in CRLF text a blank line arrives as `"\r"`, is not empty, and gets indented. The output then has trailing whitespace. The issue notes that Jinja2 uses `splitlines()` and leaves the line blank, and that the Go port behaves the same way.

## Why this fix
It is a small targeted check at the point where blank lines are detected. Switching the splitting logic would be a larger change and would risk other behavior. We kept the `\r` in the output so line endings survive. We fixed Go too, since it shares the same snapshot tests. We added two cases to `tests/inputs/filters.txt` (`indent-crlf`, `indent-crlf-blank`) with an updated snapshot, plus a changelog entry. The PR says the new cases fail on main in both Rust and Go, and that `cargo test --all-features`, clippy, fmt and `go test ./...` pass.

## Outcome
Merged five days after opening. No review comments are recorded.
