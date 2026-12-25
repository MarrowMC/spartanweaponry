# Spartan Weaponry (Unofficial Marrow Port)

![Spartan Weaponry on standalone Marrow](docs/cover.webp)

An unofficial, clean-room [Marrow](https://marrowmc.com) port of [ObliviousSpartan/SpartanWeaponry](https://github.com/ObliviousSpartan/SpartanWeaponry) `3.2.1` (commit `e45342c53cd2c6fb185d149019fd326e4c1ac696`, `Apache-2.0`), written in Blood for unmodified vanilla Minecraft `26.4.1`.

> **Disclaimer:** This is an unofficial port. It is not made by, endorsed by, or affiliated with ObliviousSpartan or upstream contributors.
>
> **Status: `BLOCKED_ON_CORE` (untagged working slice).** This repository is pushed untagged while 12 additive Marrow core gaps (`GAP-SW-01`..`GAP-SW-12`) remain open. No `v0.0.1` release will be tagged until every row in [`PARITY.md`](PARITY.md) is `done`.

## What Works Today

- **Full 486-item catalog and 20 mob head blocks (`535` `MCNT` records):** 18 tiered melee weapon types across 18 materials (7 vanilla including copper, 11 `c:*` modded metals), clubs and cestus, 36 longbows and heavy crossbows, 72 throwing weapons, 11 arrows, 9 bolts, 8 quivers, 4 quiver upgrade parts, dynamite, weapon oil, 3 creative tabs, 1 mob effect, 3 particles, 20 sound events, 1 keybind (`I`), and 1 criterion trigger.
- **10 mob heads (floor and wall):** 3D cuboid models for blaze, enderman, spider, cave spider, zombified piglin, husk, stray, drowned, illager, and witch using vanilla `26.4.1` entity textures (zero Mojang PNGs bundled).
- **Melee traits and combat:** Zero-allocation trait math (`@budget(max_heap_allocs: 0)`), including Backstab, Chest Damage Bonus, Damage Absorption, Two-Handed I/II, Reach I/II, Sweep I, Lightweight, Heavy, Decapitate, and Battle Hammer Slam.
- **Weapon oils:** 18 built-in oils plus 16 vanilla harmful potion oils. Apply through crafting (`marrow:custom_crafting`), offhand right-click, or `/spartanweaponry applyOil` / `applyPotionOil` / `clearOil`. Includes tinted coating models across Spartan Weaponry weapons and all 7 vanilla swords (including copper sword), live use counts, and `oil_damage_boosted` particles.
- **Quivers and `QuiverScreen`:** 4, 6, 9, and 12 slot arrow and bolt quivers backed by native `minecraft:container` so `smithing_transform` upgrades and world reloads preserve full item components (including tipped potion contents). Includes priority-slot pips, ammo-collect toggle, offhand slot, locked active quiver slot, auto-feed/return, and optional `MarrowMC/accessories` back-slot support.
- **Ranged working slice:** Longbows draw and fire real vanilla `arrow`, `spectral_arrow`, and `tipped_arrow` with quiver auto-feed. Heavy crossbows load bolts with sounds and `HudLoadState`. Unsupported custom projectiles fail closed without consuming ammo.
- **UI, tooltips, HUD, and config:** Native Minecraft-style `kit_vanilla` 9-slice `QuiverScreen` and 3-tab `ConfigScreen` (`/swconfig`), Shift-expandable trait tooltips, inline oil coating and beveled quiver slot-grid tooltips, `HudQuiverAmmo` and `HudOilUses` plates, and 7 locales.
- **Data-driven `26.4.1` content:** 508 recipes (including 16 potion-to-oil brewing recipes and 9 `crafting_imbue` tipped ammo recipes), 9 enchantments, 4 damage types, 57 villager trades, 23 loot tables (20 block + 3 chest injections), 112 tag files, 42 `weapon_traits` files, and 515 advancements (33 progression + 482 recipe).

## Blocked on Marrow Core

See [`PARITY.md`](PARITY.md) for the full 60-row matrix (`35` done, `25` blocked):

- `GAP-SW-01` (P0): `MENB` v2 custom `AbstractArrow`, oriented/spinning 3D throwing-weapon renderers, bouncing fused `ThrowableItemProjectile`, and `.ProjectileEvent` (all 10 custom projectile entities).
- `GAP-SW-02` (P0): `ArrowItem` and `ProjectileWeaponItem` bases, skeleton bow AI, conditional `startUsingItem`, dynamic `getUseAnimation`, and `Loyalty` compatibility on throwing weapons.
- `GAP-SW-03` (P0): `WorldWrite.explode` for `dynamite` and `explosive_arrow`.
- `GAP-SW-04` (P0): Component-aware `marrow:custom_brewing` for the 20 chained oil brewing mixes and `BrewingStandMenu$PotionSlot.onTake` for `spartanweaponry:brew_oil`.
- `GAP-SW-05` (P0): `QuickStrike` invulnerability frames, `ArmorPiercing` split, `CombatEventInfo` damage-type/direct-entity fields, `MITX` v2 (`Weapon.disableBlockingForSeconds`, `BLOCK_TRANSFORMER`, `BLOCKS_ATTACKS`, `MITX_FLAG_CAN_SWEEP`, declarative attribute modifiers), server attack-strength ticker, `freezing`/`breath_of_the_nautilus` canonical effect IDs, instant-effect `hurtTime` bypass, and non-player `isPassenger()`.
- `GAP-SW-06`..`GAP-SW-12` (P1): `.ItemPickup` (quiver `AmmoCollect` and throwing UUID merge), `.AnvilEval` (throwing-weapon combine), `.EntityTeleport` / `EFF_FLAG_PREVENT_TELEPORT` (`ender_disruption`), `SPAWN_KIND_FINALIZE` (mob weapon spawns), `BLOCK_BASE_SKULL` / `BLOCK_BASE_WALL_SKULL` (16-way skulls), `HUD_SUPPRESS_CROSSHAIR` + client `player_use_state`, and `MITD` v2 creative-tab variants / `SmithingTemplateItem` / `tag_smelting` & `tag_blasting` (22 modded-metal recipes) / potion registry query.

## Verification

Verified against Marrow `0.3.7` (`snap-bb690a97`, `SDK_SCHEMA_HASH = 0xEFD215AE648041DD`) on Minecraft `26.4.1`:

- `marrow check . --strict-wiring`: passed (`0` violations).
- `marrow test`: `15/15` passed (including `MCNT` counts, `@budget(max_heap_allocs: 0)` combat math, 1,000-step quiver conservation fuzz, corrupt-blob and spoofed-C2S rejection, and `SimHost` tests).
- `marrow fuse --compile --release --include-c-tags`: `5,135,616 B` (`blake3 4d987d986ff53cbd..`, `mcnt=535`, `mtag=618`, `mrcp2=508`, `mmdl=2494`, `mloc2=6603`).
- Live headless E2E (`--headless --strict-input --strict-logs --require-runtime`): `767/767` checks passed across `tests/e2e/01_core_gameplay_720p.json` (`344/344`, `relaunch=true`), `tests/e2e/02_ultrawide_1440p.json` (`77/77`, `3440x1440` `guiScale: 3`), and `tests/e2e/03_demo_audio_720p.json` (`346/346`, silent OpenAL Soft WAV capture `mean_volume: -30.7 dB`, `max_volume: -5.1 dB`).

## Build and Test

```sh
marrow check . --strict-wiring
marrow test . --sdk <path-to-marrow-sdk> --db <temp-db>
marrow fuse --compile . -o out/spartanweaponry.clot --mc 26.4.1 --sdk <path-to-marrow-sdk> --db <temp-fuse-db> --release --include-c-tags
```

## License and Credits

- Licensed under [Apache-2.0](LICENSE). Upstream license preserved in [LICENSE-UPSTREAM](LICENSE-UPSTREAM), with attribution in [NOTICE](NOTICE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- Original mod, design, and assets by **ObliviousSpartan**, with art and weapon ideas by **xwerffx** and translations by upstream contributors.