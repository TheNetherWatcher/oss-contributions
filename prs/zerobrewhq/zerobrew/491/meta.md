# perf(zb_io): cache fontconfig's fc-cache output between installs

- **Repo:** zerobrewhq/zerobrew (8259★)
- **PR:** https://github.com/zerobrewhq/zerobrew/pull/491
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-10-30
- **Closed/merged:** 2026-11-03
- **Issue:** zerobrewhq/zerobrew#448
- **Diff:** +612 -0 in 4 files
- **Languages:** Rust

## What

fontconfig post-install reran slow fc-cache scan on every warm install.

## How

New FontCache in zb_io post_install caches fc-cache output keyed on prefix, keg path, args, fonts config files and font dir mtimes; hit restores files, miss runs fc-cache and stores atomically via staging dir + rename.

## Impact

fc-cache --force --really-force 3.27 s vs key computation ~19 ms + restore ~40 ms (macOS Apple Silicon, 386 font dirs)
