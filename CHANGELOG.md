# Changelog

All notable changes to this unofficial Marrow port of Spartan Weaponry are recorded here.

## Unreleased (57/60 Parity - Pending 3 Zero-ABI Core Fixes)

No release tag has been cut yet. `v0.0.1` is held until `GAP-SW-F1`..`GAP-SW-F3` in `PARITY.md` land in Marrow core and all 60/60 rows are verified live.

### Highlights

- Wired all 12 Pillar M primitives on standalone Marrow `0.3.8` (`sdk: "^0.3.8"`, `include_c_tags: true`) for Minecraft `26.4.1`, advancing `PARITY.md` from `35/60` to `57/60`.
- Verified `17/17` `marrow test` cases, `0`-warning release fuse (`553` `MCNT` records, `531` recipes), `0`-violation `--sandbox` pack check, and `1,460/1,460` live headless E2E checks across 5 scenarios (including 2-mod `MarrowMC/accessories` `v0.0.1` co-load and silent OpenAL Soft WAV capture).

### Projectiles, Ranged & Explosives

#### Improvements

- Registered 18 `MENB` v2 projectile entities (material-textured arrows and bolts, explosive arrow, spectral bolt, throwing knife, tomahawk, javelin, boomerang, thrown dagger, and bouncing fused dynamite).
- Wired `ITEM_BASE_ARROW`, `ITEM_BASE_BOW`, `ITEM_BASE_CROSSBOW`, `MITX_FLAG_EXPLICIT_START_USE`, `Loyalty` support on throwing weapons, and `WorldWrite.explode` for dynamite and explosive arrows.
- Added returning boomerang flight, bounce, `Collectorang` item carrying, `Propel`, `Razor's Edge`, `Incendiary`, `Lucky Throw`, `Hydrodynamic`, `Supercharge`, `Expanse`, `Sharpshooter`, `Piercing`, `Multishot`, and exact 1-bolt heavy crossbow conservation.

### Combat, Oils, Quivers & World

#### Improvements

- Added declarative `MIAM` attribute modifiers (Reach, Sweep ratio, Lightweight/Heavy), `MITX_FLAG_CAN_SWEEP`, 50% `ArmorPiercing`, `ShieldBreach`, `BlockTransformer` battleaxe stripping, `BlocksAttacks` parrying dagger, attack-strength-gated Hammer Slam, `ED_FLAG_IS_PASSENGER`, and `EFFECT_APPLY_BYPASS_HURT_TIME`.
- Enabled `EFF_FLAG_PREVENT_TELEPORT` on `ender_disruption`.
- Added `marrow:custom_brewing` (`brew_oil.json`) for all 20 chained oil mixes, `spartanweaponry:brew_oil` advancement trigger on `PotionSlot.onTake`, and 22 modded-metal `marrow:tag_smelting`/`marrow:tag_blasting` recipes plus 22 recipe advancements.
- Added `.ItemPickup` quiver auto-collect and throwing-weapon UUID merge, `.AnvilEval` throwing-weapon combine, and `SPAWN_KIND_FINALIZE` mob weapon spawning.
- Migrated 16/20 mob head blocks (8/10 heads) to `BLOCK_BASE_SKULL`/`WALL_SKULL` (`MSKL`) with 16-way rotation, `NOTE_BLOCK_SOUND`, `HEAD` wear, tilted witch hat, and emissive glowing Enderman eyes.
- Registered `quiver_compartment` as a native `SmithingTemplateItem` (`MSMT`) with 8 GUI slot sprites, and populated oil and tipped-ammo `CreativeModeTab` variants via `WorldRead.potion_list`/`potion_id`.

#### Bug fixes

- Fixed `accessories.api.v1` `ACC_OP_GET_EQUIPPED` response decoding (`u16` entry count at offset 3, entries at offset 5) so worn back-slot quivers render in 3D, auto-collect, auto-feed/stow, and open with `I`.
- Fixed heavy crossbow bolt double-consumption by adopting vanilla `CrossbowItem.onUseTick`'s `minecraft:charged_projectiles` on load and calling `USE_HAND_STOP` on fire.
- Deferred `QuickStrike` `entity_set_invulnerable_time` to `on_server_tick` so it does not cancel the triggering hit at the head of `LivingEntity.hurtServer`.

### UI & HUD

#### Improvements

- Added `HudCrosshairHeavyCrossbow` (converging 4-tick reticle, green when aimed) and `HudCrosshairThrowingWeapon` (converging double-chevron + `ammo/max` readout) with `HUD_SUPPRESS_CROSSHAIR` and `WorldRead.local_player_use_state`.
- Removed duplicate `Applies to` / `Ingredients` lines on `quiver_compartment` now drawn natively by `SmithingTemplateItem`.