# add pub_static_became_const lint

- **Repo:** obi1kenobi/cargo-semver-checks (1703★)
- **PR:** https://github.com/obi1kenobi/cargo-semver-checks/pull/1761
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-10-16
- **Closed/merged:** 2026-10-17
- **Issue:** obi1kenobi/cargo-semver-checks#1757
- **Diff:** +348 -0 in 9 files
- **Languages:** Rust

## What

New lint for a public static replaced by a public const at the same path, which breaks &raw const (E0745).

## How

Adds pub_static_became_const.ron query (major/deny), registers it in query.rs, adds old/new test crates and updates related test crates/snapshots.
