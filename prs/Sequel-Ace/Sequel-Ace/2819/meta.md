# #fixed Resolve ~ in SSH config Include lines

- **Repo:** Sequel-Ace/Sequel-Ace (7565★)
- **PR:** https://github.com/Sequel-Ace/Sequel-Ace/pull/2819
- **Type:** bug
- **Status:** open
- **Opened:** 2026-11-27
- **Closed/merged:** -
- **Issue:** https://github.com/Sequel-Ace/Sequel-Ace/issues/2744
- **Diff:** +5 -1 in 2 files
- **Languages:** Objective-C, Swift

## What

SSH configs with `Include ~/.ssh/conf.d/*.conf` matched no files when the tunnel was opened from Sequel Ace, so hosts defined in included files could not be resolved.

## How

Set `HOME` for the ssh task to the real home folder using the existing `FileManager.userHomeDirectoryPath` (marked `@objc`). In the sandbox `$HOME` is the app container, and ssh expands `~` in `Include` via glob(3), which reads `$HOME`.

## Impact

`Include ~/...` lines resolve as they do in Terminal. Not built locally (no Xcode); cause reproduced with `HOME=... ssh -G`, build left to CI.
