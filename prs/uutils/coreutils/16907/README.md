# uucore: use embedded English locale without probing the locales dir
uutils/coreutils · https://github.com/uutils/coreutils/pull/16907 · performance · merged · opened 2026-11-27

## What we did
English runs now take the embedded bundle straight away instead of locating the locales directory and reading the English .ftl files from disk.

## How we caught it
Issue #16862 (filed by maintainer oech3) asked to cut startup syscalls and to noop for embedded English. Counted syscalls with strace on a Linux VM across old/new builds with an installed share/locales layout.

## Why this fix
build.rs always embeds en-US for uucore and the utility, so the disk lookup only re-reads the same strings. Guarded on the utility having embedded strings so the help-template alias handling stays unchanged. A second change (cache current_exe) was dropped: it saved only 2 syscalls because most readlinks come from canonicalize.

## Results
~25 fewer syscalls per English run, ~6% faster startup for echo/true.

## Outcome
Merged on 2026-11-27 after two review rounds (sylvestre: check embedded locale once; oech3: strace test proving the locales dir is not touched).
