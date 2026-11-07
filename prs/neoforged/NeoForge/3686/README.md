# [26.1] Fix mod list appearing empty when searching while scrolled
neoforged/NeoForge · https://github.com/neoforged/NeoForge/pull/3686 · bug fix · open · 2026-10-22

## What we did
After `ModListWidget#refreshList` rebuilds its entries, it now calls `setScrollAmount(scrollAmount())`. That clamps the scroll position to the new, shorter list and repositions the entries. The diff is three lines, including a comment.

## How we caught it
Issue #3655, filed by LegendaryRylex. With a scrolled mod list, a search that matched mods near the top showed an empty list until one mouse-wheel step. Returning from a mod's Config screen did the same.

## Why this fix
The root cause, as described in the issue and in our PR, is that `refreshList` clears the list and re-adds entries with `addEntry`. That places each entry relative to the current scroll amount. The scroll amount was never clamped to the shorter list, so entries landed above the visible area. Re-applying the current scroll amount reuses the widget's own clamping. The config round-trip case goes through the same path, so it is fixed too. We built `:neoforge:compileClientJava` and ran `checkFormatting` on 26.1.x. We did not test in game. The PR also notes that the reworked 26.3.x screen may have the same problem, which we did not verify.

## Outcome
Still open. The only activity is the automated PR-publishing comment. No maintainer review has been recorded yet.
