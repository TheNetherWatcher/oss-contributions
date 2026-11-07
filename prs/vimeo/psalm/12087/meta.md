# Reset $_SESSION after session_unset()

- **Repo:** vimeo/psalm (5911★)
- **PR:** https://github.com/vimeo/psalm/pull/12087
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-02
- **Closed/merged:** 2026-10-07
- **Issue:** vimeo/psalm#9198
- **Diff:** +28 -0 in 2 files
- **Languages:** PHP

## What

Psalm kept the old $_SESSION type after session_unset(), so reads of just-set keys were not flagged.

## How

Handles session_unset() in NamedFunctionCallHandler like $_SESSION = []: drops narrowed entries and sets the variable to an empty array; adds valid/invalid tests in SuperGlobalsTest.
