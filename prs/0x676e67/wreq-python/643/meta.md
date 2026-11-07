# feat(proxy): enable system proxy support by default

- **Repo:** 0x676e67/wreq-python (1513★)
- **PR:** https://github.com/0x676e67/wreq-python/pull/643
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-10-09
- **Closed/merged:** 2026-10-10
- **Issue:** 0x676e67/wreq-python#607
- **Diff:** +77 -13 in 3 files
- **Languages:** Rust,Markdown

## What

Clients now honor OS-configured proxies (macOS, Windows) by default, not only env vars.

## How

Enables wreq's system-proxy Cargo feature in Cargo.toml (Cargo.lock updated) and documents it in the proxy guide; opt out with no_proxy=True or explicit proxies.
