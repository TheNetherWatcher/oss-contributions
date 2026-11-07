# fix(core-bridge): bump rustls-webpki to 0.103.16 (RUSTSEC-2026-0382)
temporalio/sdk-typescript · https://github.com/temporalio/sdk-typescript/pull/2581 · security dependency bump · closed without merging · 2026-10-26 (opened 2026-10-24)

## What we did
We bumped `rustls-webpki` from 0.103.13 to 0.103.16 in `packages/core-bridge/Cargo.lock`. We used `cargo update -p rustls-webpki --precise 0.103.16`, so no other crates changed. We added a `changelog/security/` fragment. Version 0.103.16 rejects certificate paths that contain the distrusted emSign intermediates.

## How we caught it
Issue #2580, filed by another user (eugenemed), pointed out that the core-bridge lockfile (v1.24.0 and main) still pinned the version affected by RUSTSEC-2026-0382. We commented on the issue to claim it before opening the PR.

## Why this fix
The advisory is fixed in 0.103.16, and a lockfile-only precise update is the smallest change that picks up the fix, with no manifest or API impact. `cargo check --locked` in `packages/core-bridge` passed, and the changelog check passed.

## Outcome
Closed unmerged. The CLA check could not be completed because the CLA service was failing, and the maintainer (chris-olszewski) said they could not override it for legal reasons. He addressed the issue in PR #2585 instead and thanked us for the PR. The fix landed upstream through that PR, not ours.
