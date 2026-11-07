# Write ESC as a unicode escape instead of the TOML 1.1-only \e
python-poetry/tomlkit · https://github.com/python-poetry/tomlkit/pull/641 · bug fix · merged 2026-10-12 · opened 2026-10-09

## What we did
Since the TOML 1.1 update (#456), `dumps()` wrote the ESC character (`\x1b`) as `\e` in basic strings, multiline basic strings and quoted keys. `\e` is valid only in TOML 1.1, so output could no longer be read by TOML 1.0 parsers such as stdlib `tomllib`, which raised a decode error. We excluded `e` from the encoding table, so ESC is written as `\u001b`, which both versions accept. The parser still accepts `\e` on input.

## How we caught it
No linked issue is recorded. From the PR text, we traced the regression to the 1.1 change: `_compact_escapes` is derived from the escape table that gained `e`. The failing case is a round-trip through `tomllib`. How the problem was first noticed is not recorded.

## Why this fix
The root cause is that the encode table was derived from the decode table. Changing only the encode side is the narrowest fix. It restores 1.0-compatible output and leaves 1.1 parsing alone, so no input that worked before breaks. The alternative of reverting `\e` support would have dropped valid 1.1 input. Tests cover dumping ESC in a value, a quoted key and a multiline string, with a round-trip. They also check that the output loads with `tomllib` (skipped below Python 3.11), and that parsing `"\e"` and `"""\e"""` still yields `\x1b`. The PR states the full suite (1100 tests) and pre-commit hooks passed locally.

## Outcome
Merged three days after opening, with no review discussion recorded. The change is 33 additions and 1 deletion.
