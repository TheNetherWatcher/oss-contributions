# fix(toml): escape control characters in strings and keys

- **Repo:** mikefarah/yq (16231★)
- **PR:** https://github.com/mikefarah/yq/pull/2927
- **Type:** bug
- **Status:** open
- **Opened:** 2026-10-17
- **Closed/merged:** -
- **Issue:** mikefarah/yq#2926
- **Diff:** +77 -2 in 3 files
- **Languages:** Go

## What

TOML encoder used Go %q for strings and keys, emitting escapes TOML does not define (\x01, \a, \v, \x7f).

## How

New tomlQuote helper uses only TOML escapes (\b \t \n \f \r \" \\) and \uXXXX/\UXXXXXXXX; used in encoder and decoder; encode and roundtrip tests added.
