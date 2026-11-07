# Serialise very large and very small floats in exponent notation

- **Repo:** ron-rs/ron (4061★)
- **PR:** https://github.com/ron-rs/ron/pull/638
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-22
- **Closed/merged:** 2026-10-23
- **Issue:** ron-rs/ron#637
- **Diff:** +118 -20 in 5 files
- **Languages:** Rust

## What

Very large/small floats serialised as huge decimal expansions (1e300 -> 303 chars).

## How

serialize_f32/f64 use {:?} (shortest round-trip, exponent notation) and drop the manual .0 suffix; tests added.
