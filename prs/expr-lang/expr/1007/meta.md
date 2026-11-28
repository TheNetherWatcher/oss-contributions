# perf(builtin): avoid quadratic string scans in uniq

- **Repo:** expr-lang/expr (8068★)
- **PR:** https://github.com/expr-lang/expr/pull/1007
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-22
- **Closed/merged:** 2026-11-22
- **Issue:** -
- **Diff:** +64 -4 in 2 files
- **Languages:** Go

## What

Expr's uniq builtin compared each element against every kept value and re-boxed v.Index(i).Interface() on every comparison; quadratic for lists with many distinct strings.

## How

Read each element once; after 16 distinct values, index strings in a map[string]struct{} seeded from kept values. Non-strings keep the runtime.Equal scan. Order unchanged; tests for named strings, mixed values.

## Impact

expr.Run uniq+join: 2.5x at 32 items, 10x at 128, 43x at 512; projected email lists 3.7-13x. All-identical lists ~2% slower.
