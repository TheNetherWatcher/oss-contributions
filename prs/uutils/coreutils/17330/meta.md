# uucore: skip the locales dir for locales without a translation

- **Repo:** uutils/coreutils (24452★)
- **PR:** https://github.com/uutils/coreutils/pull/17330
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-09
- **Closed/merged:** -
- **Issue:** uutils/coreutils#16862
- **Diff:** +86 -24 in 3 files
- **Languages:** Rust

## What

A locale with no translation (e.g. de_DE) still resolved the locales directory and tried to read a .ftl file that doesn't exist, then fell back to English.

## How

build.rs records which locales have .ftl files in the source tree (AVAILABLE_LOCALES, None for crates.io builds); setup_localization sends locales outside that list down the embedded-English path used for en-US.

## Impact

Linux aarch64, multicall install, `ls /` with LANG=de_DE.UTF-8: 125 -> 95 syscalls, file/readlink syscalls 41 -> 11, 2.1 -> 2.0 ms. fr_FR and C unchanged. uucore locale tests (40) + localization integration tests (6) pass.
