# uucore: skip the locales dir for locales without a translation
uutils/coreutils · https://github.com/uutils/coreutils/pull/17330 · performance · open · opened 2026-12-09

## What we did
Locales that have no translation now use the embedded English strings straight away, the same as English, instead of searching the locales directory for a file that isn't there.

## How we caught it
Follow-up to #16907. On issue #16862 maintainer oech3 asked whether locales missing at build time could skip the lookup too. Checked with strace on the Oracle VM: de_DE did 30 more syscalls than C for the same output.

## Why this fix
build.rs already walks the locale files, so listing which locales exist costs nothing at runtime. Builds without a source tree (crates.io) keep the runtime lookup.

## Results
de_DE now matches C exactly: 125 -> 95 syscalls, ~4% faster `ls /` startup.

## Outcome
Open, waiting for review.
