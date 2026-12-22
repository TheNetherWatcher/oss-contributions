# DISPARITY: Disparity Index (#698)
TA-Lib/ta-lib · https://github.com/TA-Lib/ta-lib/pull/700 · feature · closed-unmerged · opened 2026-12-11

## What we did
New TA function TA_DISPARITY (Nison's Disparity Index): input's distance from its moving average in percent of the average, any MA type, default SMA 20, per the maintainer-ruled spec card #698. Three input files (yaml/c/md) for the ta_codegen generator, regenerated to C/Rust/Java/C#/TS/Go; scratch-buffer MA so in-place works; PPO's trailing-zero rule for windowed MAs. Fixed a stream-state bug the cross-language gate caught (lookback assigned before the MA call wasn't captured).

## How we caught it
Found via the oss-contribution-finder sweep (12-11): a good-first-issue spec card with every decision already ruled by the owner, explicitly meant for a contributor working with an AI assistant. Claimed on the issue first.

## Why this fix
Followed the card's rulings and the repo's own /new-ta-func process; started from MAENV/PPO input files so the code matches the existing style. Golden values come from actually running an independent implementation, as the repo requires.

## Results
Goldens from the card (1e-12) and trading-signals 8.4.1 run on the regtest corpus (1e-10); bitwise vs TA_MA/SUB/DIV/MULT for every MA type; zero-window and param legs; mutation-checked. C+Rust 254/254 green locally.

## Outcome
Closed without merging on 2026-12-12. Java/C#/TS/Go legs left to CI.
