# add pub_static_became_hidden_const lint
obi1kenobi/cargo-semver-checks · https://github.com/obi1kenobi/cargo-semver-checks/pull/1765 · new lint · merged · 2026-10-17

## What we did
Added the `pub_static_became_hidden_const` lint. It flags a public `static` replaced by a `#[doc(hidden)]` `const` at the same path. Major-level, deny, with a witness hint of `let _ = &raw const <path>;`. It comes with a new test crate and snapshot updates, including entries in neighbouring lints' snapshots.

## How we caught it
Self-sourced gap, filed as issue #1764. While working on #1761 (`pub_static_became_const`), the maintainer suggested a combined lint for this case. We saw that neither `pub_static_became_const` (needs the const to remain public API) nor `pub_static_now_doc_hidden` (matches only statics) catches static to hidden const.

## Why this fix
One lint reports both effects: the item leaves the public API, and `&raw const` on it stops compiling (E0745). That follows the maintainer's suggestion rather than extending the two existing lints. It uses the same severity and witness style as `pub_static_became_const`. Per the project's repo style it is one commit, with test crates and snapshots regenerated via the project's script and `INSTA_UPDATE=always cargo test`. No change requests were made in review.

## Outcome
Approved ("Nice work!") and merged within two hours. The maintainer also invited us to the project Discord.
