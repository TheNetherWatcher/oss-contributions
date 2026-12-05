# fix(zb_io, zb_cli): keep migrating when a Homebrew formula was removed upstream
zerobrewhq/zerobrew · https://github.com/zerobrewhq/zerobrew/pull/505 · bug · merged · opened 2026-11-21

## What we did
zb migrate passed every Homebrew leaf to one brew info --json=v1 call, and a single removed formula made brew fail the whole call so migrate exited before doing anything. When the batch call fails, each leaf is looked up on its own. Leaves brew cannot resolve are skipped and listed as a note before the confirmation prompt and again in the final summary; the rest migrate as usual. CHANGELOG entry added.

## How we caught it
Taken from a user-reported issue (#502): zb migrate aborted when one installed Homebrew formula, python@3.8, no longer exists upstream.

## Why this fix
If every leaf fails, the original brew error is still returned, since that points at brew itself being broken rather than one stale formula.

## Results
Unit test with a fake brew script that rejects python@3.8: a batch of git, python@3.8 and jq resolves git and jq and reports python@3.8 as skipped. cargo fmt, clippy -D warnings and cargo test --workspace pass.

## Outcome
Merged on 2026-12-01.