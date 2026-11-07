# add pub_static_became_const lint
obi1kenobi/cargo-semver-checks · https://github.com/obi1kenobi/cargo-semver-checks/pull/1761 · new lint · merged · opened 2026-10-16, merged 2026-10-17

## What we did
We added a `pub_static_became_const` lint. It matches a public `Static` in the baseline to a public `Constant` at the same importable path, and it requires a major bump. It comes with test crates, a registration in `query.rs`, and a witness hint, `let _ = &raw const path;`.

## How we caught it
Issue #1757, filed by the maintainer (obi1kenobi). It describes how replacing `pub static VALUE` with `pub const VALUE` breaks downstream code that takes the raw address, with error E0745, even though the name, type and value are unchanged.

## Why this fix
A static is a memory location and a const is a value, so the change is a real semver break. A dedicated lint gives the user a specific message, which the maintainer prefers over approximating it with other lints. We added a witness so the lint shows concrete failing code. In the PR we flagged an edge case where a static becomes a `#[doc(hidden)]` const. Not recorded: how the test crates were verified. From the diff, they cover the new and old versions of the crate.

## Outcome
Merged on 2026-10-17. obi1kenobi approved it ("excellent work"). He said a follow-up `pub_static_became_hidden_const` lint for the doc-hidden case would be welcome, and invited more PRs.
