# Remove dead hasAmmo parameter from ArrowLooseEvent

- **Repo:** neoforged/NeoForge (2134★)
- **PR:** https://github.com/neoforged/NeoForge/pull/3662
- **Type:** dead-code
- **Status:** merged
- **Opened:** 2026-10-17
- **Closed/merged:** 2026-10-19
- **Issue:** neoforged/NeoForge#3592
- **Diff:** +25 -2 in 4 files
- **Languages:** Java

## What

ArrowLooseEvent#hasAmmo() could never be false.

## How

Removes the field, getter and constructor parameter from ArrowLooseEvent, the parameter from EventHooks#onArrowLoose, and updates the BowItem and CrossbowItem patches.
