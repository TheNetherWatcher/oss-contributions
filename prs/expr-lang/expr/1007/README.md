# perf(builtin): avoid quadratic string scans in uniq
expr-lang/expr · https://github.com/expr-lang/expr/pull/1007 · performance · merged · opened 2026-11-22

## What we did
Expr's uniq builtin compared each element against every kept value and re-boxed v.Index(i).Interface() on every comparison; quadratic for lists with many distinct strings. Read each element once; after 16 distinct values, index strings in a map[string]struct{} seeded from kept values. Non-strings keep the runtime.Equal scan. Order unchanged; tests for named strings, mixed values.

## How we caught it
Found by a Codex scout reading hot builtins in active Go repos; verified diff, runtime.Equal semantics (strings only equal strings) and reran tests.

## Why this fix
A string index is the standard dedupe; the threshold keeps tiny lists on the existing cheap scan, and runtime.Equal never equates a string with a non-string.

## Results
expr.Run uniq+join: 2.5x at 32 items, 10x at 128, 43x at 512; projected email lists 3.7-13x. All-identical lists ~2% slower.

## Outcome
Merged on 2026-11-22.
