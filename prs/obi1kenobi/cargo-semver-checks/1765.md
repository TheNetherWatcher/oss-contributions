# add pub_static_became_hidden_const lint

- **Repo:** obi1kenobi/cargo-semver-checks (1703★)
- **PR:** https://github.com/obi1kenobi/cargo-semver-checks/pull/1765
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-10-17
- **Closed/merged:** 2026-10-17
- **Issue:** obi1kenobi/cargo-semver-checks#1764
- **Diff:** +252 -0 in 13 files
- **Languages:** Rust

## What

New lint flags a public static replaced by a #[doc(hidden)] const at the same path, which leaves the public API and breaks &raw const (E0745).

## How

Adds pub_static_became_hidden_const.ron query, registers it in query.rs, new old/new test crate and snapshots; same major/deny level as pub_static_became_const.
