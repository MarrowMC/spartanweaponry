# Spartan Weaponry Parity Ledger

- **Port:** `spartanweaponry` (`https://github.com/MarrowMC/spartanweaponry`)
- **Upstream:** `ObliviousSpartan/SpartanWeaponry` `3.2.1` (branch `1.20.1`, commit `e45342c53cd2c6fb185d149019fd326e4c1ac696`, 2025-08-03, `Apache-2.0`, `LICENSE` blob `261eeb9e9f8b2b4b0d119366dda99c6fd7d35c64`)
- **Target:** Standalone Marrow `0.3.8` (`snap-40b25370`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`; Pillar M `#713`, `#734`, `#758`, `#798` + `#744`, `#753`, `#779`, `#804`), Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`
- **Status:** `BLOCKED_ON_CORE` (untagged; `v0.0.1` is held until the 3 small zero-ABI follow-up core fixes `GAP-SW-F1`..`GAP-SW-F3` land)
- **Summary:** `60` tracked rows: `57` `done`, `3` `blocked` across `GAP-SW-F1`..`GAP-SW-F3` (plus `6` explicitly excluded Forge-only compat integrations).

## 1. Content Registration & Items (486 / 486 registered in `MCNT`)

| # | Upstream Feature / Group | Count | Status | Notes |
|---|---|---:|---|---|
| 1 | Basic crafting components (`handle`, `pole`, `explosive_charge`, `greaseball`, `simple_handle`, `simple_pole`) | 6 | `done` | Registered in `defs.blood`, 26.4.1 `items/*.json` and models. |
| 2 | Tiered melee weapons (18 types x 18 materials: 7 vanilla + 11 modded metals) | 324 | `done` | Dagger, parrying dagger, longsword, katana, saber, rapier, greatsword, battle hammer, warhammer, spear, halberd, pike, lance, glaive, quarterstaff, battleaxe, flanged mace, scythe. Includes vanilla `copper` and 11 `c:*` modded metals. |
| 3 | Clubs & cestus (`wooden_club`, `studded_club`, `cestus`, `studded_cestus`) | 4 | `done` | Fixed stale upstream `base/cestus.json` texture ref (`items/cestus_model` -> `item/cestus`). |
| 4 | Tiered ranged weapons (longbow & heavy crossbow x 18 materials; leather replaces stone) | 36 | `done` | `ITEM_BASE_BOW` and `ITEM_BASE_CROSSBOW` via `MEXT`/`MIT2`, draw/pull/loaded/firing `items/*.json` selectors. |
| 5 | Tiered throwing weapons (throwing knife, tomahawk, javelin, boomerang x 18 materials) | 72 | `done` | `MITX_FLAG_EXPLICIT_START_USE`, `extra_enchants = "minecraft:loyalty"` (`MIT2_FLAG_EXTRA_ENCHANTS_PRIMARY`), UUID-linked ammo metadata, and empty-outline models. |
| 6 | Arrows (wooden/copper/iron/diamond/netherite + 5 tipped + explosive) | 11 | `done` | `ITEM_BASE_ARROW` bound to material-textured `ENT_BASE_ARROW` entities; `potion_duration_scale: 0.125f` on all tipped variants. |
| 7 | Bolts (bolt, copper, diamond, netherite + 4 tipped + spectral) | 9 | `done` | `ITEM_BASE_ARROW` bound to material-textured `ENT_BASE_ARROW` entities with exact `armor_pierce_pct` (12.5% / 25% / 50%); `potion_duration_scale: 0.125f` on all tipped variants. |
| 8 | Quivers (small/medium/large/huge arrow & bolt quivers: 4/6/9/12 slots) | 8 | `done` | Backed by native `minecraft:container` (`WorldWrite.component_set_container`) and `custom_model_data` fullness states. |
| 9 | Quiver upgrade parts (`quiver_compartment`, `medium/large/huge_quiver_brace`) | 4 | `done` | `quiver_compartment` registered as native `SmithingTemplateItem` (`MEXT`/`MSMT`). |
| 10 | `dynamite` | 1 | `done` | Bound to bouncing fused `ENT_BASE_FUSED_THROWN` entity with `WorldWrite.explode`. |
| 11 | `weapon_oil` (18 built-in oils + 16 vanilla harmful potion oils) | 1 | `done` | Tinted bottle item, `sw_*` `custom_data`, dynamic tooltip & name, and creative-tab variants. |
| 12 | Mob head items (10) & floor/wall blocks (20) | 10 / 20 | `done` | Blaze, enderman, spider, cave spider, zombified piglin, husk, stray, drowned, illager, witch. Zero Mojang PNGs bundled. |
| 13 | 16-way `SkullBlock` / `WallSkullBlock` / `StandingAndWallBlockItem` + `SkullBlockRenderer` | 20 | `blocked:GAP-SW-F1` | 16/20 blocks (8/10 heads: blaze, enderman with emissive glowing eyes, zombified piglin, husk, stray, drowned, illager, witch with tilted 4-part hat) are live on `BLOCK_BASE_SKULL`/`WALL_SKULL` (`MSKL`) with 16-way `ROTATION`, `NOTE_BLOCK_SOUND` (`custom_head` verified), and `HEAD` wear in `F5`. Remaining 4/20 (`spider_head`, `cave_spider_head`, and wall variants) stay on 4-way 3D cuboid models until `MSKL` adds `SKULL_PRESET_SPIDER = 6` (`texOffs(32, 4)` on `64x32`). |
| 14 | Creative mode tabs (Vanilla Materials, Modded Materials, Arrows & Bolts) | 3 | `done` | All 3 tabs verified live on creative page `2 / 2`, including oil and tipped-ammo variants. |
| 15 | `ender_disruption` mob effect registration | 1 | `done` | Registered in `MCNT` with `EFF_FLAG_PREVENT_TELEPORT` and custom HUD icon. |
| 16 | Custom particles (`damage_boosted`, `damage_reduced`, `oil_damage_boosted`) | 3 | `done` | Registered in `MCNT` with migrated particle JSONs and sprites; verified live on oiled melee hit. |
| 17 | Sound events (20 events, 23 vanilla sound refs) | 20 | `done` | Zero upstream `.ogg` files; all 23 vanilla sound refs verified in `26.4.1` asset index `36.json` and captured via OpenAL Soft WAV. |
| 18 | Keybind (`key.spartanweaponry.access_quiver`, default `I`) | 1 | `done` | Opens `QuiverScreen` for hotbar and `accessories` back-slot quivers. |
| 19 | Advancement criterion trigger (`spartanweaponry:brew_oil`) | 1 | `done` | Fired via `CRAFT_KIND_BREW_TAKE` (`BrewingStandMenu$PotionSlot.onTake`); `White Wolf Alchemy` toast and `BREW_OIL_ADV_OK` verified live. |

## 2. Projectiles, Ranged & Explosions

| # | Upstream Feature / Group | Count | Status | Notes |
|---|---|---:|---|---|
| 20 | Custom arrow entities (`arrow`, `wooden/copper/iron/diamond/netherite_arrow`, `explosive_arrow`) + `ArrowRenderer` | 7 | `done` | `ENT_BASE_ARROW` + `MPRJ` with exact per-material textures, `base_damage`, `range_mult`, `Power`/`Flame`/`Infinity`, and `potion_contents` post-hurt effects. |
| 21 | Custom bolt entities (`bolt`, `copper/diamond/netherite_bolt`, `spectral_bolt`) + `ArrowRenderer` | 5 | `done` | `ENT_BASE_ARROW` + `MPRJ` with exact per-material textures, `armor_pierce_pct`, `Piercing`, `Multishot` (side bolts creative-only pickup), and `spectral_bolt` 200-tick Glowing (`SPECTRAL_GLOWING_OK`). |
| 22 | Throwing weapon entities (`throwing_weapon`, `throwing_knife`, `tomahawk`, `javelin`, `boomerang`) + thrown dagger | 5 | `done` | `ENT_BASE_THROWN_WEAPON` with `ORIENTED`, `SPIN_PITCH`, and `SPIN_YAW_FLAT` renderers, `thrown_weapon_player` damage type, boomerang return arc + bounce + `Collectorang` (`COLLECTORANG_DIAMOND_OK`), and thrown dagger (`DAGGER_THROWN_OK`). |
| 23 | `dynamite` bouncing fused projectile entity | 1 | `done` | `ENT_BASE_FUSED_THROWN` (`fuse_ticks: 60`, `restitution: 0.45`, `gravity: 0.04`, smoke/flame trail, bounce, `PROJ_EV_FUSE_EXPIRED`). |
| 24 | `ArrowItem` & `ProjectileWeaponItem` (`BowItem`/`CrossbowItem`) item bases | 56 | `done` | All 20 arrows/bolts use `ITEM_BASE_ARROW`; 18 longbows use `ITEM_BASE_BOW`; 18 heavy crossbows use `ITEM_BASE_CROSSBOW` (including skeleton bow AI and dispenser support). |
| 25 | Longbow firing vanilla & custom arrows | 18 | `done` | Real draw duration, velocity/damage scaling, `Power`/`Flame`/`Infinity`, quiver auto-feed, and custom/explosive/tipped arrows verified live. |
| 26 | Heavy crossbow loading, aiming, firing & `HudLoadState` | 18 | `done` | Loads bolts (syncing `minecraft:charged_projectiles` and preserving tipped potion ID), aims with `Sharpshooter`, fires 1 or 3 (`Multishot`) bolts with exact 1-bolt conservation (`8 -> 7 -> 7` verified after 35t load + 30t aim). |
| 27 | Conditional `startUsingItem`, dynamic `getUseAnimation(ItemStack)` & cancellable `MarrowCrossbowItem.onUseTick` | 36 | `blocked:GAP-SW-F3` | `MITX_FLAG_EXPLICIT_START_USE`, `player_start_using_item` (incl. `USE_HAND_STOP`), and `CrossbowItem.isCharged` dynamic `getUseAnimation` all work. Remaining core bug: `MarrowCrossbowItem.onUseTick` calls `super.onUseTick` before `dispatchUseLifecycle`, so mods cannot suppress vanilla `loading_start`/`loading_mid` sounds while aiming a charged crossbow or delay auto-load past 25 ticks for `Heavy`-trait crossbows. |
| 28 | World explosions (`dynamite`, `explosive_arrow`, `disable_terrain_damage`, `mob_griefing`) | 2 | `done` | Uses `WorldWrite.explode` (`EXPLODE_BLOCKS \| EXPLODE_DROPS` gated on `!disable_terrain_damage && mob_griefing`). Both verified live (`EXPLOSIVE_ARROW_BLAST_OK` + 5-block dynamite crater). |

## 3. Weapon Traits, Combat & Oils

| # | Upstream Feature / Group | Count | Status | Notes |
|---|---|---:|---|---|
| 29 | Core melee traits (Backstab, Chest Damage Bonus, Damage Absorption, Two-Handed I/II, Reach I/II, Sweep I, Lightweight, Heavy, Mounted bonus, Decapitate, Versatile, Nausea/Knockback/Hammer Slam) | 42 defs | `done` | Zero-alloc `@budget(max_heap_allocs: 0)` math in `combat.blood`; `entity_interaction_range = 7.0` (Netherite Pike in creative) and Hammer Slam verified live. |
| 30 | `QuickStrike` (reduced invulnerability frames, `14` ticks) | 1 | `blocked:GAP-SW-F2` | Wired via deferred `WorldWrite.entity_set_invulnerable_time`, but `Mc264Projectiles.handleSetInvulnTime` calls `Entity.setInvulnerableTime(ticks)` (which triggers `Entity.isTemporarilyInvulnerable()` total immunity for `ticks` full ticks in `26.4.1`) in addition to `LivingEntity.damageCooldownTime = ticks`. |
| 31 | `ArmorPiercing` (50% melee; 12.5% / 25% / 50% bolts) & damage-type attribution | 2 | `done` | `MIT2.armor_pierce_pct` + `WorldWrite.set_armor_pierce_out` + `WorldRead.combat_damage_extra()`. Verified live: `diamond_warhammer` (8.5 dmg, 50% AP) vs 20-armor/8-toughness Husk dealt `40.0 -> 34.719376f` (exact). |
| 32 | `ShieldBreach` (halberd), `BlockTransformer` (battleaxe strip/scrape), `BlocksAttacks` (parrying dagger) | 3 | `done` | `MIT2` `disable_blocking_secs = 5.0`, `block_transformer_id = "minecraft:axe"` (`BATTLEAXE_STRIP_OK` verified live), and `MIT2_FLAG_BLOCKS_ATTACKS`. |
| 33 | `Sweep II/III` without `Sweeping Edge` & declarative `MIAM` attribute modifiers | 3 | `done` | `MITX_FLAG_CAN_SWEEP` + `MEXT`/`MIAM` (`entity_interaction_range`, `sweeping_damage_ratio`, `attack_speed` `ADD_MULTIPLIED_BASE`) shown in vanilla tooltips. Verified live: `diamond_greatsword` hit 2 adjacent Husks for `40.0 -> 31.636f` each. |
| 34 | Server `HammerSlam` attack-strength gate & non-player mounted check | 2 | `done` | `WorldRead.player_attack_strength(pid, 0.0) >= 1.0`, `WorldWrite.player_reset_attack_strength(pid)`, and `ED_FLAG_IS_PASSENGER` on `WorldRead.entity_details`. |
| 35 | Weapon oil application (crafting `marrow:custom_crafting`, offhand+RMB, `/spartanweaponry applyOil` / `applyPotionOil` / `clearOil`) | 34 | `done` | Includes 7 vanilla swords (incl. `minecraft:copper_sword`) and 978 `*_oiled` models. Verified live (`20 -> 19` uses, `oil_damage_boosted` particles, glass bottle return). |
| 36 | `PotionToOilBrewingRecipe` (16 vanilla harmful potions) | 16 | `done` | Native `26.4.1` `minecraft:brewing` JSONs. |
| 37 | Chained `OilBrewingRecipe` mixes (20 base/long/strong oil recipes) | 20 | `done` | `data/spartanweaponry/recipe/brew_oil.json` (`marrow:custom_brewing`) + `CRAFT_KIND_BREWING` + `oil_brewing_output`. Verified live: `weapon_oil` -> `undead` -> `undead_strong`. |
| 38 | `minecraft:freezing` & `minecraft:breath_of_the_nautilus` effects + instant `MobEffect` bypassing `hurtTime` | 3 | `done` | Uses `WorldWrite.entity_effect_ex` with `EFFECT_APPLY_BYPASS_HURT_TIME` for instant potion oils and canonical effects `40`/`41`. |
| 39 | `ender_disruption` teleport prevention | 1 | `done` | `EFF_FLAG_PREVENT_TELEPORT` blocks Enderman, Shulker, Ender Pearl, and Chorus Fruit teleports. Verified live (pearl thrown, player remained at `[12.5, 64.0, 12.5]`). |
| 40 | `weapon_traits` data files | 42 | `done` | All 42 upstream JSONs preserved under `data/spartanweaponry/weapon_traits/`. |

## 4. Quivers, Inventory, Enchantments & World

| # | Upstream Feature / Group | Count | Status | Notes |
|---|---|---:|---|---|
| 41 | `QuiverScreen` (4/6/9/12 slots, left/right/shift click, priority pip, ammo-collect toggle, offhand slot, locked active quiver slot) | 8 | `done` | Rebuilt with `kit_vanilla` 9-slice bevels; 1,000-step conservation fuzz, spoofed-C2S rejection, and full JVM relaunch persistence verified live. |
| 42 | Quiver auto-feed & return to offhand + `smithing_transform` upgrades (4->6->9->12) | 6 | `done` | Native `minecraft:container` preserves full `meta_id` across upgrades, reloads, and `accessories` back-slot equip. |
| 43 | Quiver `AmmoCollect` pickup & throwing-weapon UUID merge | 2 | `done` | `.ItemPickup` (`on_item_pickup` + `item_pickup_set_consumed`) verified live for hotbar quivers, `accessories` back-slot quivers, throwing knife (`1 -> 0`), and tomahawk (`1 -> 0`). |
| 44 | Anvil throwing-weapon ammo/durability combine + XP cost | 1 | `done` | `.AnvilEval` (`on_anvil_eval` + `anvil_set_result` + optional rename). Verified live: `10/16 + 4/16 -> 14/16` `Iron Throwing Knife`. |
| 45 | Custom enchantments (data-driven `26.4.1` JSONs) | 9 | `done` | `collectorang`, `expanse`, `hydrodynamic`, `incendiary`, `lucky_throw`, `propel`, `razors_edge`, `sharpshooter`, `supercharge` (plus `throwing_element` exclusive set). |
| 46 | Throwing enchantment runtime effects & `Loyalty` compatibility | 7 | `done` | `propel`, `razors_edge`, `incendiary`, `lucky_throw` (via temporary `entity_set_traits` looting bonus), `hydrodynamic` (`0.98` water inertia), `collectorang` (`PROJ_STATE_CARRY_ENTITY`), and `minecraft:loyalty` (`/enchant @p minecraft:loyalty 3` + return verified live). |
| 47 | Damage types (`armor_piercing_melee`, `armor_piercing_bolt`, `thrown_weapon_player`, `thrown_weapon_mob`) | 4 | `done` | Migrated to `26.4.1` data-driven JSONs and tags (`0` fuse warnings). |
| 48 | Recipes (shaped 432, shapeless 14, smithing 30, imbue 9, smelting 3, blasting 3, brewing 16, custom crafting 1, custom brewing 1) | 509 | `done` | Zero collisions with vanilla `26.4.1` recipes. |
| 49 | Modded-metal `marrow:tag_smelting` / `marrow:tag_blasting` recipes | 22 | `done` | All 11 modded metals x 2 (`c:nuggets/<metal>`) + 22 matching recipe advancements migrated (`531` total recipes, `537` total advancements). |
| 50 | Tags (`spartanweaponry` 70 item tags incl. `contantan_weapons` + `constantan_weapons`, `c:*`, `minecraft:*`, `accessories`) | 112 | `done` | Zero `forge:` references; `include_c_tags: true` set in `marrow.blood`. |
| 51 | Villager trades (weaponsmith & fletcher, `26.4.1` data-driven JSONs) | 57 | `done` | Migrated to `data/spartanweaponry/villager_trade/`. |
| 52 | Chest loot injection (weaponsmith, fletcher, end city) & block loot tables (20) + mob head drops | 23 | `done` | Wired via `HOOK_LOOT_MODIFY` and config toggles; 20 skull block loot tables included. |
| 53 | Mob weapon spawning (zombie/husk/zombie villager, skeleton/stray/bogged, wither skeleton, piglin, piglin brute) | 5 | `done` | `HOOK_ENTITY_SPAWN` (`SPAWN_KIND_FINALIZE = 4`, 5% normal / 25% hard). Verified live on hard difficulty (Husks with iron longswords/sabers/daggers/greatswords, Skeletons with wooden/leather/iron longbows). |
| 54 | Creative tab component-patched variants (17 built-in oils, harmful potion oils, 9x tipped ammo) + dynamic potion registry query | 3 | `done` | `Ui.creative_tab_set_stacks` + `Ui.component_intern_client` (`MCP1`) + `WorldRead.potion_list`/`potion_id`. Verified live in both `basic` and `arrows_bolts` tabs. |
| 55 | `SmithingTemplateItem` base for `quiver_compartment` (cycling slot icons & descriptions) | 1 | `done` | `MEXT`/`MSMT` + 8 GUI sprites under `assets/spartanweaponry/textures/gui/sprites/container/slot/`. Verified live in Smithing Table. |
| 56 | Advancements (33 progression + 504 recipe advancements) | 537 | `done` | Loaded cleanly in `26.4.1`; progression and `brew_oil` toasts verified live. |

## 5. UI, HUD, Tooltips, Commands, Config & Localization

| # | Upstream Feature / Group | Count | Status | Notes |
|---|---|---:|---|---|
| 57 | Tooltips (dynamic names, traits + Shift details, `MIAM` modifiers, inline oil coating, inline beveled quiver slot-grid) | 4 | `done` | Built via `HOOK_ITEM_TOOLTIP` and `TooltipCmdBuilder`; verified live. |
| 58 | HUD plates (`HudQuiverAmmo`, `HudOilUses`, `HudLoadState`) + no pause-screen leak | 3 | `done` | Sharp translucent plates, configurable anchors/offsets, verified live at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`). |
| 59 | Custom ranged/throwing crosshairs (`HudCrosshairHeavyCrossbow`, `HudCrosshairThrowingWeapon`) & smooth `HudLoadState` | 2 | `done` | `HUD_SUPPRESS_CROSSHAIR` (`1 << 5`) + `WorldRead.local_player_use_state`. Converging 4-tick crossbow reticle (turns green when aimed) and double-chevron throwing reticle + `ammo/max` readout verified live. |
| 60 | Brigadier `/spartanweaponry` (`/sw`), `/swconfig`, 3-tab `ConfigScreen`, `.bcfg` persistence, 7 locales, optional `MarrowMC/accessories` quiver back-slot | 6 | `done` | Verified live in 2-mod co-load with `MarrowMC/accessories` `v0.0.1` (`104/104`): equip in `back` slot, 3D worn quiver on `ATTACH_BONE_BODY` (with dynamic filled/empty model), auto-collect, auto-feed/stow, and `I` keybind open. |

## 6. Intentional Exclusions (Forge-Only Compat)

- `apotheosis` integration (Forge-only mod; not on Marrow).
- `jeed` effect-description metadata (Forge-only mod).
- `weapon_attributes` (Better Combat, Forge/Fabric-only).
- `curios` integration (replaced with optional `MarrowMC/accessories` `data/accessories/tags/item/back.json` + `accessories.api.v1` IPC).
- `forge` namespace tags and conditions (migrated to `c:*` and `minecraft:*`).
- `shouldersurfing_plugin.json` (Forge/Fabric-only mod).
- Note: upstream `3.2.1` does not have an `OilCauldron`; oils are brewed in a Brewing Stand and applied via crafting, offhand right-click, or `/spartanweaponry applyOil`.