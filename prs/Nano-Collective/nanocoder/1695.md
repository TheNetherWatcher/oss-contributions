# fix(hooks): expand $FILE in formatter and hook commands on Windows

- **Repo:** Nano-Collective/nanocoder (2554★)
- **PR:** https://github.com/Nano-Collective/nanocoder/pull/1695
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-09
- **Closed/merged:** 2026-10-12
- **Issue:** Nano-Collective/nanocoder#1688
- **Diff:** +227 -2 in 6 files
- **Languages:** TypeScript

## What

On Windows, formatter/hook commands using $FILE ran with the literal text, so files silently stayed unformatted.

## How

New toPlatformHookCommand() in runHookCommand rewrites $VAR/${VAR} path variables to cmd.exe %VAR% on Windows (quote-aware, refuses values cmd can't hold literally); free-text vars never rewritten; POSIX unchanged; docs and tests updated.
