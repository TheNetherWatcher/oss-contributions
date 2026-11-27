# #fixed Resolve ~ in SSH config Include lines
Sequel-Ace/Sequel-Ace · https://github.com/Sequel-Ace/Sequel-Ace/pull/2819 · bug · open · opened 2026-11-27

## What we did
Gave the ssh child process the real home folder in `HOME`, reusing the app's existing getpwuid-based helper.

## How we caught it
Issue #2744 (label "PR Welcome") from a finder run. The reporter showed `~` working in `IdentityFile` but not in `Include`. Running `ssh -G` with a fake `HOME` reproduced it exactly: `Include` globs with `GLOB_TILDE` (reads `$HOME`), while `IdentityFile` uses `getpwuid()`.

## Caveats
No Xcode on the machine, so the app was not built or run; the PR says so and relies on CI.
