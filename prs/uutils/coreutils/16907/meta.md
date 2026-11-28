# uucore: use embedded English locale without probing the locales dir

- **Repo:** uutils/coreutils (24452★)
- **PR:** https://github.com/uutils/coreutils/pull/16907
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-27
- **Closed/merged:** 2026-11-27
- **Issue:** uutils/coreutils#16862
- **Diff:** +17 -4 in 1 file
- **Languages:** Rust

## What

With an English locale every utility still resolved the locales directory (current_exe readlink, is_dir/canonicalize probes) and read uucore/en-US.ftl and <util>/en-US.ftl from disk, although English is always embedded.

## How

setup_localization builds the embedded English bundle and returns before get_locales_dir when the locale is en-US and the utility has embedded strings; other locales and invoked names like [ keep the old path.

## Impact

Linux aarch64, LANG unset: echo 93 -> 68 syscalls, ls 108 -> 83, readlink 8 -> 0, .ftl opens 2 -> 0; echo startup 991 -> 930 us (hyperfine, 3000 runs). Distro-patched en-US.ftl on disk no longer used (flagged). 786 integration tests + uucore locale tests pass.
