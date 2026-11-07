# cue: update grammar to tree-sitter-cue v0.2.0
helix-editor/helix · https://github.com/helix-editor/helix/pull/16389 · grammar and highlight-query update · open (no review yet) · opened 2026-10-17

## What we did
We moved the CUE grammar pin to `cue-lang/tree-sitter-cue` at v0.2.0 and updated `highlights.scm` for the new syntax nodes. The spread `...` is highlighted again, integer multipliers such as `1Ki` use the new `multiplier` node, and we added highlights for `func`, `try`/`else`/`otherwise`/`fallback`, `->`, function parameters, labeled arguments, and the `#` of closed lists and structs.

## How we caught it
Issue #16386, filed by another user (cuematthew), reported that the pinned grammar was stale and that three existing patterns no longer matched everything. The issue also listed suggested query additions, which we took as the starting point.

## Why this fix
The old grammar URL redirects to the cue-lang repo, so the pin now points at the canonical source and the v0.2.0 commit. The queries are updated because three old patterns (`ellipsis`, `si_unit`, uncalled `builtin_function`) lost coverage under the new node names. One gap is left as is and documented in the PR: an uncalled builtin such as `x: len` is now a plain `identifier`, so `@function.builtin` no longer applies there. Called builtins are unchanged. We fetched and built the grammar locally. `hx --health cue` reported the parser and queries OK, and `cargo xtask query-check cue` passed.

## Outcome
Open. No maintainer comments or reviews yet.
