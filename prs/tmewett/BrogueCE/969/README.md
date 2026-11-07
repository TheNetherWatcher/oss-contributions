# Free beckoned/teleported captives after they move
tmewett/BrogueCE · https://github.com/tmewett/BrogueCE/pull/969 · bug fix · open · 2026-10-30

## What we did
In `Items.c`, `beckonMonster()` and the `BE_TELEPORT` bolt effect now free a captive after it moves, not before. Both calls skip a monster that died during the move, so the player is not told they freed a dead monster. A note was added in `changes/`. The PR targets `master` because it is a gameplay change that could affect replays.

## How we caught it
Issue #959, filed by HdotCrinkle with a recording. A shackled or caged monster that was beckoned or teleported became an ally but left its held item at the old tile, which for a cage means the item is unreachable without a key. A commenter named in the PR (brturn) traced the cause in the issue.

## Why this fix
Both paths called `freeCaptive()` first. That runs `becomeAllyWith()` and then `makeMonsterDropItem()`, so the item dropped at the old location. Reordering fixes the cause with no new state. If teleport finds no destination, the captive is still freed in place, as before. We built with `make TERMINAL=YES`, and the seed catalog comparisons were identical for brogue, rapid and bullet. The recording in the issue is from 1.15.1 and desyncs on turn 1 even on unmodified `master`, so we could not use it. The replay regression suite is not in the repo, so we did not run it.

## Outcome
Open. No maintainer comments or reviews are recorded yet.
