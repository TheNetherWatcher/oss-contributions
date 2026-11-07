# Add minor lint: `function_added`
obi1kenobi/cargo-semver-checks · https://github.com/obi1kenobi/cargo-semver-checks/pull/1779 · new lint · merged · opened 2026-10-22, merged 2026-11-01

## What we did
We added a new opt-in (allow-by-default) minor lint, `function_added`. It reports a public API function in the current crate whose importable path has no function in the baseline. It ships with a test crate and snapshots. The test crate covers a new top-level fn, a new fn in an existing `pub mod`, a private-module fn re-exported at the root, and an existing fn re-exported at a new path. It also covers what must not be reported: private fns, `#[doc(hidden)]` fns, unexported fns in private modules, and new inherent methods.

## How we caught it
It wasn't a bug. It was a gap in the lint set, tracked in the maintainer's issue #949 ("New lints: Opt-in minor lints for added functionality"). We picked the "adding a new public API function" item, which had no lint yet. Our local notes say we claimed it ourselves first.

## Why this fix
The lint is the inverse of `function_missing`. We wrote it the same way as the existing `union_added` and `pub_static_added` lints, so it matches the project's conventions. It matches on importable path rather than function identity. That means a function re-exported at a new path counts as newly added, which is the right thing for semver, since a new path is new public API. Inherent methods are left to `inherent_method_added`. The PR notes that new snapshot entries in other test crates are all functions reachable at a path that didn't exist before. Like `union_added`, it also reports the `*_changed_kind` crates, where a type was replaced by a function of the same name. No maintainer review comments shaped the code. Not recorded: any alternative designs considered.

## Outcome
Merged on 2026-11-01. The maintainer replied "Thanks! Sorry for the wait." It's part of #949 and doesn't close it.
