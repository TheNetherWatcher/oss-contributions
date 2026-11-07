# Skip normalization of latin1 strings in localeCompare and normalize
quickjs-ng/quickjs · https://github.com/quickjs-ng/quickjs/pull/1896 · performance · open (no review yet) · opened 2026-11-06

## What we did
`localeCompare` and `normalize` no longer convert 8-bit strings to UTF-32 and run full normalization. Two latin1 strings are compared directly. For `normalize`, a latin1 string is returned as is for NFC, and an ASCII string is returned as is for any form. Wide strings behave as before. Sorting 200k latin1 strings with `localeCompare` went from 423 ms to 136 ms, and `normalize()` on 58-char ASCII over 1M calls from 321 ms to 21 ms. These are macOS arm64 Release, best of 3, and wide-string paths were unchanged within noise.

## How we caught it
Self-sourced. The source had two `TODO(bnoordhuis) skip normalization when input is latin1` comments in `js_string_localeCompare`. We read the code and benchmarked it. No issue was filed.

## Why this fix
Every code point in U+0000..U+00FF is NFC quick-check Yes with combining class 0, and none of them compose, so latin1 is already NFC. Only ASCII is invariant under NFD, NFKC and NFKD, so the shortcut is limited to ASCII there. The order of checks in `normalize` is kept: ToString(this), then ToString(form), then RangeError. We compared outputs of master and the branch on 2M random `localeCompare` pairs, all 65,536 single-char latin1 pairs, and 300k random strings across 5 forms. They were identical. We added tests to `tests/test_builtin.js`. `make test` matches master, where `test_poll_handler_order` already fails, and the test262 string and normalize directories show 0 failures.

## Outcome
Open. No maintainer comments or reviews yet.
