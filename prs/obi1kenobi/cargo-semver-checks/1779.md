# Add minor lint: `function_added`

- **Repo:** obi1kenobi/cargo-semver-checks (1703★)
- **PR:** https://github.com/obi1kenobi/cargo-semver-checks/pull/1779
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-10-22
- **Closed/merged:** 2026-11-01
- **Issue:** obi1kenobi/cargo-semver-checks#949
- **Diff:** +352 -0 in 8 files
- **Languages:** Rust

## What

Adds minor lint function_added for new public API functions.

## How

New function_added.ron query (inverse of function_missing) wired in query.rs, with test crate covering reported/unreported cases.
