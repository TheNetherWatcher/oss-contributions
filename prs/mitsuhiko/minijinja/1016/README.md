# Speed up the title filter and string concatenation
mitsuhiko/minijinja · https://github.com/mitsuhiko/minijinja/pull/1016 · performance · open · opened 2026-11-07

## What we did
minijinja's title filter pushed every character through the write!/format machinery into a zero-capacity String; the ~ operator always used format!. title pre-sizes the String, pushes ASCII via to_ascii_upper/lowercase and extends non-ASCII from to_uppercase(); string_concat gets a fast path when both operands are strings. CHANGELOG entry added.

## How we caught it
Found in a self-directed hot-path scout across active repos (reading the module's source, not the issue tracker), then confirmed with a before/after benchmark and a differential test comparing old and new output on large generated inputs.

## Why this fix
The formatter overhead per character dwarfs the case mapping itself; an ASCII fast path keeps full Unicode behaviour for everything else, and the exhaustive codepoint comparison proves no output change.

## Results
title ASCII 154 -> 49 µs (3.2x), non-ASCII 2.3x; ~ concat 1.6x. Old/new title output compared on 778k inputs (every codepoint to 0x30000 in 4 positions).

## Outcome
Open, awaiting review.
