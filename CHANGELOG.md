# Changelog

All notable changes to this unofficial Marrow port of Spartan Weaponry are recorded here.

## Unreleased (Working Slice - Blocked on Core)

No release tag has been cut yet. `v0.0.1` is held until `GAP-SW-01`..`GAP-SW-12` in `PARITY.md` are resolved in Marrow core and verified at 100% parity.

### Highlights

- Clean-room Blood port of `ObliviousSpartan/SpartanWeaponry` `3.2.1` (`e45342c53cd2c6fb185d149019fd326e4c1ac696`, `Apache-2.0`) targeting standalone Marrow `0.3.7` on Minecraft `26.4.1`.
- Verified `15/15` `marrow test` cases and `767/767` live headless Minecraft `26.4.1` E2E checks across `1280x720` (with full JVM relaunch), `3440x1440` ultrawide, and silent OpenAL Soft WAV audio capture.

### Content & Gameplay

#### Improvements

- Registered all 486 items, 20 floor/wall mob head blocks, 3 creative tabs, 1 mob effect (`ender_disruption`), 3 particles, 20 sound events, 1 keybind, and 1 criterion trigger (`535` `MCNT` records).
- Implemented zero-allocation melee weapon trait math, live Reach/Sweep/Lightweight/Heavy attribute modifiers, Battle Hammer Slam, and weapon oils (18 built-in + 16 vanilla harmful potion oils) with 978 oiled models plus all 7 vanilla swords.
- Implemented 4/6/9/12-slot arrow and bolt quivers backed by native `minecraft:container`, `smithing_transform` upgrades, auto-feed/return, and optional `MarrowMC/accessories` back-slot integration.
- Implemented longbow firing for vanilla arrows and heavy crossbow bolt loading; custom projectiles fail closed without consuming ammo pending `GAP-SW-01`..`GAP-SW-03`.
- Migrated 508 recipes, 9 enchantments, 4 damage types, 57 villager trades, 23 loot tables, 112 tag files, 42 `weapon_traits` files, 515 advancements, and 7 locales to `26.4.1`.

### UI & Commands

#### Improvements

- Built native Minecraft-style `QuiverScreen` and 3-tab `ConfigScreen` (`/swconfig`) with `kit_vanilla` 9-slice bevels.
- Added Shift-expandable trait tooltips, inline oil coating and beveled quiver slot-grid tooltip components, and `HudQuiverAmmo`, `HudOilUses`, and `HudLoadState` overlays.
- Added Brigadier `/spartanweaponry` (alias `/sw`) with `applyOil`, `applyPotionOil`, and `clearOil` plus autocomplete suggestions.