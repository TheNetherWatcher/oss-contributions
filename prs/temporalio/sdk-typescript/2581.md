# fix(core-bridge): bump rustls-webpki to 0.103.16 (RUSTSEC-2026-0382)

- **Repo:** temporalio/sdk-typescript (947★)
- **PR:** https://github.com/temporalio/sdk-typescript/pull/2581
- **Type:** security
- **Status:** closed-unmerged
- **Opened:** 2026-10-24
- **Closed/merged:** 2026-10-26
- **Issue:** temporalio/sdk-typescript#2580
- **Diff:** +3 -2 in 2 files
- **Languages:** Rust,TOML

## What

Bumps rustls-webpki to fix RUSTSEC-2026-0382 (distrusted emSign intermediates). Closed unmerged.

## How

Updates packages/core-bridge/Cargo.lock 0.103.13 to 0.103.16 and adds a changelog/security fragment.
