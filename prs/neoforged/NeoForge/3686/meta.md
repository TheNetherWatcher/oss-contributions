# [26.1] Fix mod list appearing empty when searching while scrolled

- **Repo:** neoforged/NeoForge (2134★)
- **PR:** https://github.com/neoforged/NeoForge/pull/3686
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-22
- **Closed/merged:** 2026-11-20
- **Issue:** neoforged/NeoForge#3655
- **Diff:** +3 -0 in 1 files
- **Languages:** Java

## What

Mod list looked empty when searching while scrolled down.

## How

After rebuilding entries in ModListWidget#refreshList, calls setScrollAmount(scrollAmount()) to clamp scroll to the shorter list.
