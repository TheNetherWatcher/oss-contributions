# Add --ctime-within and --ctime-before options
sharkdp/fd · https://github.com/sharkdp/fd/pull/2239 · feature · open · opened 2026-11-22

## What we did
Adds --ctime-within and --ctime-before, which work like --changed-within / --changed-before but filter on the file's status change time (ctime). ctime changes on move, rename or permission change and cannot be set back, so it catches files with faked or preserved mtimes. Unix only, since std has no stable ctime on Windows. Time parsing is shared with the --changed-* options through a small refactor commit, so the same durations and dates are accepted. The new options are hidden from short -h and shown in --help, the man page and zsh completion. CHANGELOG updated.

## How we caught it
Requested in issue #1437, where a Unix-only version was agreed to be fine.

## Why this fix
Reusing the --changed-* parsing keeps the options consistent and the change small.

## Results
Added test_ctime. cargo test, cargo fmt --check and cargo clippy -Dwarnings pass. The PR discloses AI assistance.

## Outcome
Open, awaiting review.
