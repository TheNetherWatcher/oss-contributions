# feat(zb_core, zb_io, zb_cli): show formula caveats after install and in info

- **Repo:** zerobrewhq/zerobrew (8271★)
- **PR:** https://github.com/zerobrewhq/zerobrew/pull/506
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-11-21
- **Closed/merged:** 2026-12-01
- **Issue:** zerobrewhq/zerobrew#452
- **Diff:** +266 -15 in 15 files
- **Languages:** Rust,Markdown

## What

zb never showed a formula's caveats, so things like where openssl@3 keeps its certs or how to set up zsh-completions were lost.

## How

Formula gains caveats: Option<String>. After an install, ExecuteResult carries each installed formula's caveats with paths filled in, and zb install / zb upgrade print them under a ==> Caveats heading; zb info fetches the formula and shows its caveats, falling back to the old output if the API is unreachable. CHANGELOG entry added.

## Impact

Unit tests for deserializing caveats (string / null / missing), placeholder and token expansion, caveats from an install, caveats for an installed keg, and CLI output layout. zb install and zb info zsh-completions against a scratch root print caveats with the prefix filled in. fmt, clippy -D warnings and cargo test --workspace pass.
