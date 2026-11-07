# perf(zb_io): cache fontconfig's fc-cache output between installs
zerobrewhq/zerobrew · https://github.com/zerobrewhq/zerobrew/pull/491 · performance · merged · opened 2026-10-30, merged 2026-11-03

## What we did
We added a cache for fontconfig's post-install step. That step runs `fc-cache --force --really-force --verbose`, which rescans every font directory on each warm install of fontconfig or anything that depends on it. The new `FontCache` builds a key and stores the step's output under `cache/post-install/fontconfig/<key>`. On a hit it copies the files into `var/cache/fontconfig` and skips `fc-cache`. A miss runs `fc-cache` unchanged and then stores the result.

## How we caught it
Issue #448 was filed by maintainer cachebag, not by us. A 2026-10-11 benchmark in it showed fontconfig going from 30 ms to 2.49 s warm, and harfbuzz and tesseract paying about the same. It follows the same approach as the CA-bundle cache in #447.

## Why this fix
The output depends only on the fontconfig version and config, and the font directories' state. The key therefore covers the prefix, keg path and args, every file under `etc/fonts`, and the path and mtime of every font directory. That is what fontconfig itself checks. Anything the key can't account for makes the step run every time. That includes relative or unknown `<dir>` entries, includes outside `etc/fonts`, and `FONTCONFIG_*` or `XDG_*` env vars. Stores go through a staging dir and a rename, so an interrupted store leaves no partial entry. On the author's machine (Apple Silicon, 386 font dirs), `fc-cache` took 3.27 s, the key about 19 ms and a restore about 40 ms. Tests use a stand-in `fc-cache` script.

Review from cachebag changed two things. Stale sibling keys are now pruned after a store, because nothing else would remove them. Restore now clears `var/cache/fontconfig` first, to match `--really-force`. The same commit fixed a Linux CI failure: GitHub's runners set `XDG_CONFIG_HOME`, so detection correctly bailed out. The tests now opt out of the process environment through a test-only switch.

## Outcome
Approved by cachebag after the changes and merged (+612). Measured impact is the per-install timings above. We have no end-to-end benchmark after the merge.
