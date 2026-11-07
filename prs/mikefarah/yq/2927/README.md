# fix(toml): escape control characters in strings and keys
mikefarah/yq · https://github.com/mikefarah/yq/pull/2927 · bug fix · open (no maintainer response recorded) · 2026-10-17

## What we did
The TOML encoder now writes strings and keys with a small `tomlQuote` helper. It uses only escapes TOML defines (`\b \t \n \f \r \" \\`) and `\uXXXX` / `\UXXXXXXXX` for other non-printable characters. Printable text, including non-ASCII, is unchanged. Before, control characters came out as Go `%q` escapes like `\x01`, `\a`, `\v`, `\x7f`, which are invalid TOML.

## How we caught it
Self-sourced from reading the encoder: `formatScalar` and `tomlKey` in `encoder_toml.go` used `%q`. We confirmed with a repro, filed as issue #2926: the YAML `a: "\^A \a \v \u007f"` encoded to TOML that `yq -p toml` rejects with `invalid escape character U+0061 'a'`, and Python's `tomllib` also rejects it. The PR and issue carry the AI-agent disclosure the repo's AGENTS.md requires.

## Why this fix
Fixing the root cause, the quoting function, covers both values and keys in one place. Alternatives like post-processing `%q` output would be fragile since `%q` and TOML differ in several escapes. We added an encode test and a roundtrip test, which fail without the fix and pass with it. `TestJSONScenarios` fails on a clean master, so it is unrelated. No review feedback has been recorded.

## Outcome
Still open. Only an automated Copilot review comment (it could not review) exists; no maintainer response so far.
