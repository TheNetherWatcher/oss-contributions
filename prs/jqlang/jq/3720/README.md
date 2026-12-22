# Implement join/1 for arrays in C
jqlang/jq · https://github.com/jqlang/jq/pull/3720 · performance · merged · opened 2026-11-07

## What we did
jq's join/1 was defined in jq itself via reduce, building the result string by repeated concatenation. Adds a C builtin for join on arrays: one pass converts each element (strings as-is, numbers/booleans tostring, null empty, others error as before) into a growing buffer; jq-defined fallback kept for semantics; tests added.

## How we caught it
Found in a self-directed hot-path scout across active repos (reading the module's source, not the issue tracker), then confirmed with a before/after benchmark and a differential test comparing old and new output on large generated inputs.

## Why this fix
The jq-level reduce re-copies the accumulator each step, so join is quadratic-ish in output length. A C builtin is how jq already handles other string-heavy builtins; the error messages and type rules were kept identical so scripts relying on them see no change.

## Results
split-then-join on 500k paths 2.43 -> 0.71 s (3.4x); join over 500k strings 2.4x; join of 200k records 1.5-2.4x.

## Outcome
Merged on 2026-12-09.
