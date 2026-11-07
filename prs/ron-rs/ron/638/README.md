# Serialise very large and very small floats in exponent notation
ron-rs/ron · https://github.com/ron-rs/ron/pull/638 · improvement (output size/readability) · merged · opened 2026-10-22, merged 2026-10-23

## What we did
`serialize_f32` and `serialize_f64` now format with `{:?}` instead of `{}`. `1e300` is written as `1e300` instead of a 303-character decimal string, and `5e-324` as `5e-324`. Output only changes for magnitudes of 1e16 or more, or below 1e-4. Ordinary values such as `1.0` and `0.1` stay the same.

## How we caught it
Self-sourced. We found it reading the serializer and filed issue #637. `Display` for Rust floats never uses exponent notation, so `f64::MAX` came out at 311 characters. The issue notes the output already round-tripped, so this was about size and readability, not correctness.

## Why this fix
`Debug` gives the shortest round-trippable form and switches to exponent notation on its own, so no custom formatter was needed. It also already appends `.0` to integral values, so we removed the manual `.0` suffix. Keeping it would have produced `1.0.0`. The `inf`, `NaN` and `-NaN` handling is unchanged. The maintainer (juntyr) said in the issue he would accept a PR as long as values round-trip, so we checked that every changed value round-trips into typed `f32`/`f64` and into an untyped `Value`, where `1e16` still parses as a float. We updated the #372 tiny-value test, which had guarded against a stray `.0`, and added a round-trip assertion to keep that intent. New tests are in `tests/637_float_exponent.rs`. juntyr asked whether NaN sign round-tripping was tested. It was only tested with `number_suffixes` on, so we added `nan_sign_roundtrips` for the plain case.

## Outcome
Merged the next day (+118/-20), with a CHANGELOG entry. It closes #637.
