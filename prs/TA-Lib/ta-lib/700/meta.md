# DISPARITY: Disparity Index (#698)

- **Repo:** TA-Lib/ta-lib (1.8k★)
- **PR:** https://github.com/TA-Lib/ta-lib/pull/700
- **Type:** feature
- **Status:** closed-unmerged
- **Opened:** 2026-12-11
- **Closed/merged:** 2026-12-12
- **Issue:** https://github.com/TA-Lib/ta-lib/issues/698
- **Diff:** +22761 -11527 in 80 files (mostly generated)
- **Languages:** C, Rust, YAML, Markdown

## What

New TA function TA_DISPARITY (Nison's Disparity Index): input's distance from its moving average in percent of the average, any MA type, default SMA 20, per the maintainer-ruled spec card #698.

## How

Three input files (yaml/c/md) for the ta_codegen generator, regenerated to C/Rust/Java/C#/TS/Go; scratch-buffer MA so in-place works; PPO's trailing-zero rule for windowed MAs. Fixed a stream-state bug the cross-language gate caught (lookback assigned before the MA call wasn't captured).

## Impact

Goldens from the card (1e-12) and trading-signals 8.4.1 run on the regtest corpus (1e-10); bitwise vs TA_MA/SUB/DIV/MULT for every MA type; zero-window and param legs; mutation-checked. C+Rust 254/254 green locally.
