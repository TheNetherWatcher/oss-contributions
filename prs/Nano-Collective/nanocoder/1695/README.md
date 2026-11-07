# Windows: make documented $FILE formatter/hook commands work

Nano-Collective/nanocoder · https://github.com/Nano-Collective/nanocoder/pull/1695 · bug fix + docs · merged · opened 2026-10-09, merged 2026-10-12

## What we did
On Windows, formatter and hook commands run through `cmd.exe`, which expands `%FILE%` and not `$FILE`. The documented `npx biome format --write "$FILE"` therefore passed the literal text `$FILE`, the file stayed unformatted, and nothing reported it. A new `toPlatformHookCommand()` now rewrites references to the path variables (`$FILE`, `$NANOCODER_FILE`, `$NANOCODER_CWD`, `$NANOCODER_SESSION_CWD`, and their `${VAR}` forms) to `%VAR%` on Windows. Unquoted references get quoted. POSIX commands are unchanged. Docs and a changeset were added.

## How we caught it
Issue by someone else: #1688, filed by addyCooks, with a Windows 11 repro showing `argv[2]="$FILE"` and no formatting.

## Why this fix
The issue offered a docs-only fix, or optional code that substitutes the value. We first planned to splice a quoted path into the command string, then dropped that. We kept the existing invariant that only config-authored text reaches the shell and the path travels solely through `env`, so only the variable's name is rewritten. Safety measures:
- Quote state is tracked, including `^"`.
- Values containing `"`, CR, LF or NUL are refused with a clear message, matching the refuse-rather-than-run approach of #1108.
- Free-text variables such as `NANOCODER_TOOL_ARGS` are never rewritten.

Tests are platform-parameterised, so the win32 branch runs on every OS. An end-to-end test runs `node fmt.cjs "$FILE"` on `a&b c.js`. We had no Windows machine. An automated review flagged one non-blocking completeness note about the variable whitelist.

## Outcome
Merged. addyCooks, the issue author, approved after testing on real Windows 11. Values with `&`, `%PATH%`, `^`, `|` and similar stayed one literal argument, and the fix worked where main did not. The maintainer asked us to claim an issue and wait for assignment before opening a PR next time.
