# Remove dead hasAmmo parameter from ArrowLooseEvent
neoforged/NeoForge · https://github.com/neoforged/NeoForge/pull/3662 · API cleanup (dead code) · merged · 2026-10-19

## What we did
`ArrowLooseEvent#hasAmmo()` could never return false. We removed the dead parameter. As merged, the old constructor and `EventHooks#onArrowLoose` overload are deprecated, and new overloads without the parameter are added. The new event constructor is `@ApiStatus.Internal`.

## How we caught it
Issue #3592, filed by another user (Fuzss). It noted the event only fires after ammo is already guaranteed, and `LivingGetProjectileEvent` now covers the old infinite-ammo use. We checked this against the decompiled `BowItem` and `CrossbowItem`. `BowItem#releaseUsing` returns early on an empty projectile stack, and the Crossbow patch passes a literal `true`.

## Why this fix
Our first version removed the parameter outright, as the issue suggests, and we flagged it as breaking. A maintainer (sciwhiz12) requested changes: NeoForge does not accept breaking changes after a stable release. We reverted to terminal deprecations plus non-deprecated overloads. Other review points were to use Markdown javadoc and drop the explanation of the old parameter. Another reviewer (pupnewfster) suggested pointing the deprecation note at the public hook `EventHooks#onArrowLoose(ItemStack, Level, Player, int)` instead of the internal constructor. We could not run a full build locally because Minecraft classes were missing, so we checked against the decompiled sources.

## Outcome
Merged after approvals from both reviewers. Released in NeoForge 26.3.0.93, and issue #3592 was closed by it.
