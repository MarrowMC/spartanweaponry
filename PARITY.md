# Spartan Weaponry Parity Ledger

- **Port:** `spartanweaponry` (`https://github.com/MarrowMC/spartanweaponry`)
- **Upstream:** `ObliviousSpartan/SpartanWeaponry` `3.2.1` (branch `1.20.1`, commit `e45342c53cd2c6fb185d149019fd326e4c1ac696`, 2025-08-03, `Apache-2.0`, `LICENSE` blob `261eeb9e9f8b2b4b0d119366dda99c6fd7d35c64`)
- **Target:** Standalone Marrow `0.3.7` (`snap-bb690a97`, `SDK_SCHEMA_HASH = 0xEFD215AE648041DD`), Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`
- **Status:** `BLOCKED_ON_CORE` (untagged working slice; `v0.0.1` is held until every `blocked:GAP-SW-*` row below is `done`)
- **Summary:** `60` tracked rows: `35` `done`, `25` `blocked` across `GAP-SW-01`..`GAP-SW-12` (plus `6` explicitly excluded Forge-only compat integrations).

## 1. Content Registration & Items (486 / 486 registered in `MCNT`)

| # | Upstream Feature / Group | Count | Status | Notes |
|---|---|---:|---|---|
| 1 | Basic crafting components (`handle`, `pole`, `explosive_charge`, `greaseball`, `simple_handle`, `simple_pole`) | 6 | `done` | Registered in `defs.blood`, 26.4.1 `items/*.json` and models. |
| 2 | Tiered melee weapons (18 types x 18 materials: 7 vanilla + 11 modded metals) | 324 | `done` | Dagger, parrying dagger, longsword, katana, saber, rapier, greatsword, battle hammer, warhammer, spear, halberd, pike, lance, glaive, quarterstaff, battleaxe, flanged mace, scythe. Includes vanilla `copper` and 11 `c:*` modded metals. |
| 3 | Clubs & cestus (`wooden_club`, `studded_club`, `cestus`, `studded_cestus`) | 4 | `done` | Fixed stale upstream `base/cestus.json` texture ref (`items/cestus_model` -> `item/cestus`). |
| 4 | Tiered ranged weapons (longbow & heavy crossbow x 18 materials; leather replaces stone) | 36 | `done` | Item definitions, draw/pull/loaded `items/*.json` selectors, and models registered. Base-class & projectile gaps tracked in rows 24-27. |
| 5 | Tiered throwing weapons (throwing knife, tomahawk, javelin, boomerang x 18 materials) | 72 | `done` | Item definitions, ammo metadata (`sw_*` in `minecraft:custom_data`), and models registered. Thrown projectile & `makeTabStack` gaps tracked in rows 22, 54. |
| 6 | Arrows (wooden/copper/iron/diamond/netherite + 5 tipped + explosive) | 11 | `done` | Item definitions and potion-tinted `items/*.json` registered. `ArrowItem` base and custom arrow entities tracked in rows 20, 24. |
| 7 | Bolts (bolt, copper, diamond, netherite + 4 tipped + spectral) | 9 | `done` | Item definitions and potion-tinted `items/*.json` registered. Custom bolt entities tracked in row 21. |
| 8 | Quivers (small/medium/large/huge arrow & bolt quivers: 4/6/9/12 slots) | 8 | `done` | Backed by native `minecraft:container` (`WorldWrite.component_set_container`) and `custom_model_data` fullness states. |
| 9 | Quiver upgrade parts (`quiver_compartment`, `medium/large/huge_quiver_brace`) | 4 | `done` | Registered; `SmithingTemplateItem` cycling slot icons tracked in row 55. |
| 10 | `dynamite` | 1 | `done` | Item registered; bouncing fused projectile and explosion tracked in rows 23, 28. |
| 11 | `weapon_oil` (18 built-in oils + 16 vanilla harmful potion oils) | 1 | `done` | Tinted bottle item, `sw_*` `custom_data`, dynamic tooltip & name. Creative tab variants tracked in row 54. |
| 12 | Mob head items (10) & floor/wall blocks (20) | 10 / 20 | `done` | Blaze, enderman, spider, cave spider, zombified piglin, husk, stray, drowned, illager, witch. 3D cuboid models reference vanilla `26.4.1` `minecraft:entity/*` textures via `assets/minecraft/atlases/blocks.json` (zero Mojang PNGs bundled). |
| 13 | 16-way `SkullBlock` / `WallSkullBlock` / `StandingAndWallBlockItem` + `SkullBlockRenderer` | 20 | `blocked:GAP-SW-10` | Currently 4-way horizontal `facing` blocks; needs `BLOCK_BASE_SKULL` / `BLOCK_BASE_WALL_SKULL` for 16-way `ROTATION`, unified floor/wall placement, animated piglin ears, and tilted witch hat. |
| 14 | Creative mode tabs (Vanilla Materials, Modded Materials, Arrows & Bolts) | 3 | `done` | All 3 tabs verified live on creative page `2 / 2`. |
| 15 | `ender_disruption` mob effect registration | 1 | `done` | Registered in `MCNT` and applied by Ender Oil / Potent Ender Oil. Teleport cancellation tracked in row 39. |
| 16 | Custom particles (`damage_boosted`, `damage_reduced`, `oil_damage_boosted`) | 3 | `done` | Registered in `MCNT` with migrated particle JSONs and sprites; verified live on oiled melee hit. |
| 17 | Sound events (20 events, 23 vanilla sound refs) | 20 | `done` | Zero upstream `.ogg` files; all 23 vanilla sound refs verified in `26.4.1` asset index `36.json` and captured via OpenAL Soft WAV. |
| 18 | Keybind (`key.spartanweaponry.access_quiver`, default `I`) | 1 | `done` | Registered in `MCNT`; opens `QuiverScreen` in-game. |
| 19 | Advancement criterion trigger (`spartanweaponry:brew_oil`) | 1 | `blocked:GAP-SW-04` | Registered in `MCNT` (`MCRT`), but requires `BrewingStandMenu$PotionSlot.onTake` hook to fire when a player extracts a brewed oil. |

## 2. Projectiles, Ranged & Explosions

| # | Upstream Feature / Group | Count | Status | Notes |
|---|---|---:|---|---|
| 20 | Custom arrow entities (`arrow`, `explosive_arrow`) + `ArrowRenderer` | 2 | `blocked:GAP-SW-01` | Needs `MENB` v2 `AbstractArrow` base, per-spawn `ItemStack`/meta, custom texture `ArrowRenderer`, `doPostHurtEffects`, and `.ProjectileEvent`. Refused cleanly without consuming ammo. |
| 21 | Custom bolt entities (`bolt`, `spectral_bolt`) + `ArrowRenderer` | 2 | `blocked:GAP-SW-01` | Needs `MENB` v2 `AbstractArrow` base, `setPierceLevel`, and armor-piercing bolt damage (`GAP-SW-05`). Heavy crossbow loads bolts and refuses firing without consuming ammo. |
| 22 | Throwing weapon entities (`throwing_weapon`, `throwing_knife`, `tomahawk`, `javelin`, `boomerang`) + thrown dagger | 5 | `blocked:GAP-SW-01` | Needs `MENB` v2 oriented/spinning 3D item projectile renderers, `getWaterInertia`, `setNoPhysics`/return, and `.ProjectileEvent`. Refused cleanly without consuming ammo. |
| 23 | `dynamite` bouncing fused projectile entity | 1 | `blocked:GAP-SW-01` | Needs `MENB` v2 bouncing fused `ThrowableItemProjectile` + fuse tick/hit callback (plus `GAP-SW-03` for detonation). |
| 24 | `ArrowItem` & `ProjectileWeaponItem` (`BowItem`/`CrossbowItem`) item bases | 56 | `blocked:GAP-SW-02` | Needed so vanilla bows/crossbows, dispensers, and `AbstractSkeleton` / `RangedBowAttackGoal` recognize SW arrows, longbows, and heavy crossbows. |
| 25 | Longbow firing vanilla arrows (`arrow`, `spectral_arrow`, `tipped_arrow`) | 18 | `done` | Real draw duration, velocity/damage scaling, `Power`/`Punch`/`Flame`/`Infinity` handling, quiver auto-feed, and `spawn_entity_nbt` verified live. |
| 26 | Heavy crossbow loading & `HudLoadState` | 18 | `done` | Loads bolts from inventory/quiver, plays loading sounds, updates `custom_model_data`, shows hotbar load state; firing blocked on `GAP-SW-01`. |
| 27 | Conditional `startUsingItem` & dynamic `getUseAnimation(ItemStack)` | 36 | `blocked:GAP-SW-02` | `MarrowItem.use` unconditionally calls `startUsingItem` when `continuousUseTicks > 0`; loaded heavy crossbow also needs stack-dependent pose and ammo-less draw refusal. |
| 28 | World explosions (`dynamite`, `explosive_arrow`, `disable_blast_terrain_damage`) | 2 | `blocked:GAP-SW-03` | Needs `WorldWrite.explode` wrapping `ServerLevel.explode` and `Level$ExplosionInteraction`. |

## 3. Weapon Traits, Combat & Oils

| # | Upstream Feature / Group | Count | Status | Notes |
|---|---|---:|---|---|
| 29 | Core melee traits (Backstab, Chest Damage Bonus, Damage Absorption, Two-Handed I/II, Reach I/II, Sweep I, Lightweight, Heavy, Mounted bonus for players, Decapitate, Versatile, Nausea/Fire/Knockback/Hammer Slam) | 42 defs | `done` | Zero-alloc `@budget(max_heap_allocs: 0)` math in `combat.blood`; live `entity_interaction_range` verified (`7.0` with Netherite Pike in creative), Hammer Slam shockwave & debuff verified live. |
| 30 | `QuickStrike` (reduced invulnerability frames) | 1 | `blocked:GAP-SW-05` | Needs `Entity.setInvulnerableTime(int)` / `getInvulnerableTime()`. |
| 31 | `ArmorPiercing` (50% melee; 12.5% / 25% / 50% bolts) & damage-type attribution | 2 | `blocked:GAP-SW-05` | Needs `LivingEntity.getDamageAfterArmorAbsorb` / `CombatRules.getDamageAfterAbsorb` split and separate `damage_type_hash` + `direct_entity_id` on `CombatEventInfo`. |
| 32 | `ShieldBreach` (halberd), `BlockTransformer` (battleaxe strip/scrape), `BlocksAttacks` (parrying dagger) | 3 | `blocked:GAP-SW-05` | Needs `MITX` v2 support for `Weapon(int, float disableBlockingForSeconds)`, `DataComponents.BLOCK_TRANSFORMER`, and `DataComponents.BLOCKS_ATTACKS`. |
| 33 | `Sweep II/III` without `Sweeping Edge` & declarative `MITX` v2 attribute modifiers | 3 | `blocked:GAP-SW-05` | Only `Sweep I` weapons are in `#minecraft:swords` (matching upstream 3.2.1). Needs `MITX_FLAG_CAN_SWEEP` in `Player.isSweepAttack` and declarative `entity_interaction_range` / `sweeping_damage_ratio` / `attack_speed` (`ADD_MULTIPLIED_BASE`) modifiers. |
| 34 | Server `HammerSlam` attack-strength gate & non-player mounted check | 2 | `blocked:GAP-SW-05` | Needs server `Player.getAttackStrengthScale(float)` / `resetAttackStrengthTicker()` and non-player `Entity.isPassenger()`. |
| 35 | Weapon oil application (crafting `marrow:custom_crafting`, offhand+RMB, `/spartanweaponry applyOil` / `applyPotionOil` / `clearOil`) | 34 | `done` | Includes 7 vanilla swords (incl. `minecraft:copper_sword`) via `assets/minecraft/items/*_sword.json` and 978 `*_oiled` models. Verified live (20 -> 19 uses on hit, `oil_damage_boosted` particles, glass bottle return). |
| 36 | `PotionToOilBrewingRecipe` (16 vanilla harmful potions) | 16 | `done` | Migrated to native `26.4.1` `minecraft:brewing` JSONs. |
| 37 | Chained `OilBrewingRecipe` mixes (20 base/long/strong oil recipes) | 20 | `blocked:GAP-SW-04` | `26.4.1` `BrewingRecipe` uses `PotionIngredient(Ingredient, Optional<PotionsPredicate>)` and cannot match `custom_data` on `weapon_oil`. Needs `marrow:custom_brewing`. |
| 38 | `minecraft:freezing` & `minecraft:breath_of_the_nautilus` effects + instant `MobEffect` bypassing `hurtTime` | 3 | `blocked:GAP-SW-05` | Missing from `HostCoreRuntime.CANONICAL_VANILLA_EFFECTS`; instant harming potion oil also needs `hurtTime` bypass. |
| 39 | `ender_disruption` teleport prevention | 1 | `blocked:GAP-SW-08` | Needs `.EntityTeleport` ext hook (or `EFF_FLAG_PREVENT_TELEPORT`) covering `Enderman.teleport`, `Shulker.teleportSomewhere`, `ThrownEnderpearl.onHit`, and `TeleportRandomlyConsumeEffect.apply`. |
| 40 | `weapon_traits` data files | 42 | `done` | All 42 upstream JSONs preserved under `data/spartanweaponry/weapon_traits/`. |

## 4. Quivers, Inventory, Enchantments & World

| # | Upstream Feature / Group | Count | Status | Notes |
|---|---|---:|---|---|
| 41 | `QuiverScreen` (4/6/9/12 slots, left/right/shift click, priority pip, ammo-collect toggle, offhand slot, locked active quiver slot) | 8 | `done` | Rebuilt with `kit_vanilla` 9-slice bevels; 1,000-step conservation fuzz, spoofed-C2S rejection, and full JVM relaunch persistence verified live. |
| 42 | Quiver auto-feed & return to offhand + `smithing_transform` upgrades (4->6->9->12) | 6 | `done` | Native `minecraft:container` preserves full `meta_id` (including tipped potion contents) across upgrades and reloads. |
| 43 | Quiver `AmmoCollect` pickup & throwing-weapon UUID merge | 2 | `blocked:GAP-SW-06` | Needs `.ItemPickup` ext hook on `ItemEntity.playerTouch(Player)` and `AbstractArrow.playerTouch(Player)`. |
| 44 | Anvil throwing-weapon ammo/durability combine + XP cost | 1 | `blocked:GAP-SW-07` | Needs `.AnvilEval` ext hook extending `Mc264Hooks.patchAnvilMenu` (`AnvilMenu.createResult()`). |
| 45 | Custom enchantments (data-driven `26.4.1` JSONs) | 9 | `done` | `collectorang`, `expanse`, `hydrodynamic`, `incendiary`, `lucky_throw`, `propel`, `razors_edge`, `sharpshooter`, `supercharge` (plus `throwing_element` exclusive set). |
| 46 | Throwing enchantment runtime effects & `Loyalty` compatibility | 7 | `blocked:GAP-SW-01` | `propel`, `razors_edge`, `incendiary`, `lucky_throw`, `hydrodynamic`, `collectorang` execute on throwing projectiles (`GAP-SW-01`); `Loyalty` without `#minecraft:enchantable/trident` needs `GAP-SW-02`. |
| 47 | Damage types (`armor_piercing_melee`, `armor_piercing_bolt`, `thrown_weapon_player`, `thrown_weapon_mob`) | 4 | `done` | Migrated to `26.4.1` data-driven JSONs and tags. |
| 48 | Recipes (shaped 432, shapeless 14, smithing 30, imbue 9, smelting 3, blasting 3, brewing 16, custom 1) | 508 | `done` | Zero collisions with vanilla `26.4.1` recipes (incl. spears, brush, bundle, harness). Copper/iron/gold cooking uses `minecraft:copper_nugget` etc. |
| 49 | Modded-metal `tag_smelting` / `tag_blasting` & runtime config-gated recipe/trade disabling | 22 | `blocked:GAP-SW-12` | 22 modded-metal cooking recipes (and 22 matching recipe advancements) skipped cleanly; needs `result_tag` + `tag_not_empty` and config-gated disabling. |
| 50 | Tags (`spartanweaponry` 70 item tags incl. `contantan_weapons` + `constantan_weapons`, `c:*`, `minecraft:*`, `accessories`) | 112 | `done` | Zero `forge:` references remain. |
| 51 | Villager trades (weaponsmith & fletcher, `26.4.1` data-driven JSONs) | 57 | `done` | Migrated to `data/spartanweaponry/villager_trade/`. |
| 52 | Chest loot injection (weaponsmith, fletcher, end city) & block loot tables (20) + mob head drops | 23 | `done` | Wired via `HOOK_LOOT_MODIFY` and config toggles; 20 skull block loot tables included. |
| 53 | Mob weapon spawning (zombie, skeleton, wither skeleton, piglin, piglin brute) | 5 | `blocked:GAP-SW-09` | Needs `SPAWN_KIND_FINALIZE = 4` on existing `HOOK_ENTITY_SPAWN` at `Mob.finalizeSpawn` / `populateDefaultEquipmentSlots`. |
| 54 | Creative tab component-patched variants (18 oils, potion oils, 9x tipped ammo, `ThrowingWeapon.makeTabStack`) + dynamic potion registry query | 3 | `blocked:GAP-SW-12` | Needs `MITD` v2 component-patched `ItemStack` entries and `Data.registry_ids("minecraft:potion")` + effect/color query. |
| 55 | `SmithingTemplateItem` base for `quiver_compartment` (cycling slot icons & descriptions) | 1 | `blocked:GAP-SW-12` | Needs `SmithingTemplateItem` item base in `Mc264ItemProps`. |
| 56 | Advancements (33 progression + 482 recipe advancements) | 515 | `done` | Loaded cleanly in `26.4.1` (`2434` total advancements); toasts verified live. |

## 5. UI, HUD, Tooltips, Commands, Config & Localization

| # | Upstream Feature / Group | Count | Status | Notes |
|---|---|---:|---|---|
| 57 | Tooltips (dynamic names, traits + Shift details, inline oil coating component, inline beveled quiver slot-grid component) | 4 | `done` | Built via `HOOK_ITEM_TOOLTIP` and `TooltipCmdBuilder`; verified live at 720p. |
| 58 | HUD plates (`HudQuiverAmmo`, `HudOilUses`, `HudLoadState`) + no pause-screen leak | 3 | `done` | Sharp translucent plates, configurable anchors/offsets, verified live at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`). |
| 59 | Custom ranged/throwing crosshairs (`HudCrosshair*`) & smooth `HudLoadState` interpolation | 2 | `blocked:GAP-SW-11` | Needs `HUD_SUPPRESS_CROSSHAIR = 1 << 4` on `Hud.extractCrosshair` and client `player_use_state` (`isUsingItem`, `getTicksUsingItem(float)`, hand). |
| 60 | Brigadier `/spartanweaponry` (`/sw`), `/swconfig`, 3-tab `ConfigScreen`, `.bcfg` persistence, 7 locales, optional `MarrowMC/accessories` quiver back-slot | 6 | `done` | 7 locales (`en_us` + 6 translations, JSONC comments stripped, 9 `tipped_*` + `26.4.1` potion + GUI keys added). Optional `accessories.api.v1` IPC + `Gpu.entity_attachments_set` on `ATTACH_BONE_BODY` (`ATTACH_KIND_ITEM`; custom 3D `QuiverModelBase` noted in `GAP-SW-12`). |

## 6. Intentional Exclusions (Forge-Only Compat)

- `apotheosis` integration (Forge-only mod; not on Marrow).
- `jeed` effect-description metadata (Forge-only mod).
- `weapon_attributes` (Better Combat, Forge/Fabric-only).
- `curios` integration (replaced with optional `MarrowMC/accessories` `data/accessories/tags/item/back.json` + `accessories.api.v1` IPC).
- `forge` namespace tags and conditions (migrated to `c:*` and `minecraft:*`).
- `shouldersurfing_plugin.json` (Forge/Fabric-only mod).
- Note: upstream `3.2.1` does not have an `OilCauldron`; oils are brewed in a Brewing Stand and applied via crafting, offhand right-click, or `/spartanweaponry applyOil`.