# Add ASCII fast paths to hot string functions
sheredom/utf8.h · https://github.com/sheredom/utf8.h/pull/151 · performance · open (approved, pending CI and merge) · 2026-11-01

## What we did
Added a plain scalar ASCII fast path (no SIMD, no libc, still constexpr in C++14) to `utf8str`/`utf8chr`, `utf8casestr`, `utf8casecmp`, `utf8len`/`utf8nlen`, `utf8valid`/`utf8nvalid` and `utf8lwr`/`utf8upr`. We added tests for ASCII runs next to multi-byte codepoints.

## How we caught it
Self-sourced by reading the header. Every byte went through full codepoint decoding, even plain ASCII, which is always a whole codepoint. Case mappings only change `A-Z` and `a-z` among ASCII.

## Why this fix
Skipping decoding for ASCII runs keeps results identical while avoiding the work. We chose scalar code to keep the header portable. A new test checks that the lower/upper codepoint functions only change letters across all 128 ASCII values, since the fast paths rely on it. A differential fuzz of 1.5M random cases per function group (invalid UTF-8, truncated sequences, NULs, byte limits) matched the old header, and a Lean proof covers equivalence. Maintainer review (sheredom) requested five changes: run the tests under C++ too, simplify a `while` condition, name locals instead of a dense condition, split a chained assignment, and drop C-style casts. All were addressed in one commit.

## Outcome
Still open. On 16 MB of ASCII text at -O2 on an Apple M4 Pro, we measured `utf8casestr` 0.13 to 2.98 GB/s, `utf8casecmp` 0.09 to 1.69, `utf8lwr`/`utf8upr` 0.25 to 3.7, `utf8str` 0.53 to 4.1, `utf8valid` 1.02 to 3.86 and `utf8len` 1.28 to 4.02. After the fixes, sheredom approved. He earlier said CI failures should be fixed by a rebase on main, and we rebased on 2026-11-05. Merge was not recorded as of this writing.
