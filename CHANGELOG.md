# Changelog

All notable changes to this unofficial Marrow port of Spartan Weaponry are recorded here.

## 2026-12-26 v0.0.2

### Highlights

- Replaced the non-square `512x150` `assets/spartanweaponry/icon.png` banner with a crisp `128x128` RGBA square icon so Mod Menu displays Spartan Weaponry's emblem instead of `?`.
- Re-verified against Marrow `v0.3.10` (`snap-ea87bda8`, `SDK_SCHEMA_HASH = 0xAB1CF759741AB108`) on Minecraft `26.4.1`, including `marrow fuzz` and a live 2-mod Mod Menu co-load.

### Assets & Mod Menu

#### Bug fixes

- Replaced `assets/spartanweaponry/icon.png` (`512x150` banner) with a `128x128` RGBA square icon showing a crossed Diamond Greatsword and Diamond Halberd (nearest-neighbor upscaled from the upstream `Apache-2.0` item sprites on a beveled dark-slate tile), and documented the derivation in `THIRD_PARTY_NOTICES.md`.

### Known Notes

- Optional modded-metal `minecraft:crafting_shaped` recipes (including the 24 `constantan_*` recipes) remain in the pack so they enable automatically whenever another mod populates `#c:ingots/<metal>`. When a metal tag is empty, vanilla logs `can't be placed due to empty ingredients` warnings because Marrow does not yet support a `tag_not_empty` load condition on vanilla shaped recipes (tracked in `MarrowMC/marrow#945`).

## 2026-12-26 v0.0.1

### Highlights

- Initial unofficial, clean-room Marrow port of `ObliviousSpartan/SpartanWeaponry` `3.2.1` (`e45342c53cd2c6fb185d149019fd326e4c1ac696`, `Apache-2.0`) for unmodified vanilla Minecraft `26.4.1`, reaching `60/60` `PARITY.md` rows.
- Requires Marrow `v0.3.10+` (post-`v0.3.9` `22ea7d81+`, `SDK_SCHEMA_HASH = 0xCFFF218DBBE7C501`, including `MarrowMC/marrow#841`).
- Verified with `17/17` `marrow test` cases, `40,000` `marrow fuzz` steps across 2 seeds (`0` traps, `0` violations), and `1,476/1,476` live headless Minecraft `26.4.1` E2E checks (including `3440x1440` ultrawide, full JVM relaunch, silent OpenAL Soft WAV audio capture, and 2-mod `MarrowMC/accessories` `v0.0.1` co-load).

### Weapons, Projectiles & Explosives

#### Improvements

- Registered all 486 items, 20 mob head blocks, 18 `MENB` v2 projectile entities, 3 creative tabs, 1 mob effect (`ender_disruption`), 3 particles, 20 sound events, 1 keybind (`I`), and 1 criterion trigger (`brew_oil`) (`553` `MCNT` records).
- Added throwing knives, tomahawks, javelins, returning boomerangs (with bounce and `Collectorang` item carrying), thrown daggers, material-textured/tipped/explosive arrows, armor-piercing and spectral (Glowing) bolts, and bouncing fused dynamite with `WorldWrite.explode`.
- Wired `ITEM_BASE_ARROW`, `ITEM_BASE_BOW`, `ITEM_BASE_CROSSBOW`, `MITX_FLAG_EXPLICIT_START_USE`, `Loyalty` on throwing weapons (without `#minecraft:enchantable/trident`), `Propel`, `Razor's Edge`, `Incendiary`, `Lucky Throw`, `Hydrodynamic`, `Supercharge`, `Expanse`, `Sharpshooter`, `Piercing`, and `Multishot`.
- Cancelled vanilla `CrossbowItem.onUseTick` while aiming a charged heavy crossbow (suppressing stray loading sounds) and before full charge on slower `Heavy`-trait crossbows (such as lead's 30-tick load), with exact 1-bolt conservation across long aims.

### Combat, Oils, Quivers & World

#### Improvements

- Added zero-allocation melee trait math, declarative `MIAM` attribute modifiers (Reach I/II, Sweep II/III ratio, Lightweight/Heavy), `MITX_FLAG_CAN_SWEEP`, 50% `ArmorPiercing`, `QuickStrike` reduced hurt-resistance frames (`14` ticks), `ShieldBreach` halberd, `BlockTransformer` battleaxe stripping, `BlocksAttacks` parrying dagger, attack-strength-gated Hammer Slam, and `EFF_FLAG_PREVENT_TELEPORT` on `ender_disruption`.
- Added 18 built-in weapon oils and 16 vanilla harmful potion oils (978 oiled models plus all 7 vanilla swords including copper), all 20 chained `marrow:custom_brewing` mixes, `spartanweaponry:brew_oil` advancement trigger on `PotionSlot.onTake`, and `EFFECT_APPLY_BYPASS_HURT_TIME` for instant potion oils.
- Added 4/6/9/12-slot arrow and bolt quivers backed by native `minecraft:container`, `smithing_transform` upgrades, `.ItemPickup` auto-collect and throwing-weapon UUID merge, `.AnvilEval` throwing-weapon combine, and optional `MarrowMC/accessories` back-slot IPC (3D worn quiver, auto-collect, auto-feed/stow, `I` keybind).
- Migrated all 20/20 mob head blocks (10 floor + 10 wall) to `BLOCK_BASE_SKULL`/`WALL_SKULL` (`MSKL`) with 16-way rotation, `StandingAndWallBlockItem`, `NOTE_BLOCK_SOUND`, `HEAD` wear, tilted 4-part witch hat, and emissive glowing Enderman, Spider, and Cave Spider eyes (zero Mojang PNGs bundled).
- Registered `quiver_compartment` as a native `SmithingTemplateItem` (`MSMT`) with cycling slot sprites, populated oil and tipped-ammo `CreativeModeTab` variants via `WorldRead.potion_list`/`potion_id`, wired `SPAWN_KIND_FINALIZE` mob weapon spawning, and shipped 531 recipes (including 22 `marrow:tag_smelting`/`tag_blasting`), 537 advancements, 57 villager trades, 9 enchantments, 4 damage types, 23 loot tables, and 7 locales.

### UI, HUD & Commands

#### Improvements

- Built native Minecraft-style `QuiverScreen` and 3-tab `ConfigScreen` (`/swconfig`) with `kit_vanilla` 9-slice bevels, plus Shift-expandable trait tooltips and inline oil coating and beveled quiver slot-grid tooltip components.
- Added `HudQuiverAmmo`, `HudOilUses`, smooth `HudLoadState`, and custom converging crosshairs (`HudCrosshairHeavyCrossbow`, `HudCrosshairThrowingWeapon` with `ammo/max`) using `HUD_SUPPRESS_CROSSHAIR` and `WorldRead.local_player_use_state`.
- Added Brigadier `/spartanweaponry` (alias `/sw`) with `applyOil`, `applyPotionOil`, and `clearOil`.

### Credits

- Thanks to **ObliviousSpartan** (original mod, design, and assets), **xwerffx** (art and weapon ideas), and all upstream translators. Licensed under `Apache-2.0`.
