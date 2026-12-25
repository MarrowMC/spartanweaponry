# Spartan Weaponry (Unofficial Marrow Port)

![Spartan Weaponry on standalone Marrow](docs/cover.webp)

An unofficial, clean-room [Marrow](https://marrowmc.com) port of [ObliviousSpartan/SpartanWeaponry](https://github.com/ObliviousSpartan/SpartanWeaponry) `3.2.1` (commit `e45342c53cd2c6fb185d149019fd326e4c1ac696`, `Apache-2.0`), written in Blood for unmodified vanilla Minecraft `26.4.1`.

> **Disclaimer:** This is an unofficial port. It is not made by, endorsed by, or affiliated with ObliviousSpartan or upstream contributors.
>
> **Status: `BLOCKED_ON_CORE` (`57/60` parity rows done, untagged).** All 12 original Pillar M gaps are wired and live-verified. `v0.0.1` is held for 3 small zero-ABI follow-up core fixes (`GAP-SW-F1`..`GAP-SW-F3`); see [`PARITY.md`](PARITY.md).

## What Works Today

- **Full 486-item catalog, 20 mob head blocks, and 18 projectile entities (`553` `MCNT` records):** 18 tiered melee weapon types across 18 materials (7 vanilla including copper, 11 `c:*` modded metals), clubs and cestus, 36 longbows and heavy crossbows, 72 throwing weapons, 11 arrows, 9 bolts, 8 quivers, 4 quiver upgrade parts, dynamite, weapon oil, 3 creative tabs, 1 mob effect, 3 particles, 20 sound events, 1 keybind (`I`), and 1 criterion trigger (`brew_oil`).
- **Custom projectiles and explosives (`MENB` v2):** Throwing knives, tomahawks, javelins, returning boomerangs (with bounce and `Collectorang` item-carrying), thrown daggers, material-textured arrows and bolts (including tipped, spectral with Glowing, and explosive arrows), and bouncing fused dynamite with `WorldWrite.explode`. Supports `Loyalty` (without `#minecraft:enchantable/trident`), `Propel`, `Razor's Edge`, `Incendiary`, `Lucky Throw`, `Hydrodynamic`, `Supercharge`, `Expanse`, `Sharpshooter`, `Piercing`, and `Multishot`.
- **Longbows, heavy crossbows, and custom crosshairs:** Real `ArrowItem`, `BowItem`, and `CrossbowItem` bases, conditional draw (`MITX_FLAG_EXPLICIT_START_USE`), exact 1-bolt conservation (including long aims), and custom aiming crosshairs (`HUD_SUPPRESS_CROSSHAIR` + `local_player_use_state`) for heavy crossbows and throwing weapons (with `ammo/max` readout).
- **Melee traits and combat:** Zero-allocation trait math (`@budget(max_heap_allocs: 0)`), declarative `MIAM` attribute modifiers (Reach I/II, Sweep II/III ratio, Lightweight/Heavy), `MITX_FLAG_CAN_SWEEP` (Sweep II/III without `Sweeping Edge`), 50% `ArmorPiercing`, `ShieldBreach` halberd, `BlockTransformer` battleaxe stripping, `BlocksAttacks` parrying dagger, attack-strength-gated Hammer Slam, and `ender_disruption` teleport blocking (`EFF_FLAG_PREVENT_TELEPORT`).
- **Weapon oils and Brewing Stand recipes:** 18 built-in oils plus 16 vanilla harmful potion oils, all 20 chained `marrow:custom_brewing` mixes, `spartanweaponry:brew_oil` advancement trigger on `PotionSlot.onTake`, 978 oiled models plus all 7 vanilla swords, and `EFFECT_APPLY_BYPASS_HURT_TIME` for instant potion oils.
- **Quivers, auto-collect, anvil combine, and `Accessories`:** 4/6/9/12-slot quivers backed by native `minecraft:container`, `.ItemPickup` auto-collect (plus throwing-weapon UUID merge), `.AnvilEval` throwing-weapon combine, `SmithingTemplateItem` (`quiver_compartment`) with cycling slot sprites, and live-verified `MarrowMC/accessories` `v0.0.1` back-slot co-load (3D worn quiver, auto-collect, auto-feed/stow, `I` keybind).
- **Mob heads, creative variants, and world integration:** 16/20 mob head blocks on `BLOCK_BASE_SKULL`/`WALL_SKULL` (`MSKL`) with 16-way rotation, `NOTE_BLOCK_SOUND`, `HEAD` wear in `F5`, tilted 4-part witch hat, and emissive glowing Enderman eyes (spider and cave spider heads stay on 4-way 3D cuboid models pending `GAP-SW-F1`). Full oil and tipped-ammo `CreativeModeTab` variants via `WorldRead.potion_list`/`potion_id`, `SPAWN_KIND_FINALIZE` mob weapon spawning, 531 recipes (including 22 `marrow:tag_smelting`/`tag_blasting`), 537 advancements, 57 villager trades, 9 enchantments, 4 damage types, 23 loot tables, and 7 locales.

## Remaining Core Follow-Ups (Zero-ABI)

- **`GAP-SW-F1`:** Add `SKULL_PRESET_SPIDER = 6` (`texOffs(32, 4)` on `64x32`) to `MSKL` so `spider_head` and `cave_spider_head` (4/20 blocks) get 16-way rotation, `NOTE_BLOCK_SOUND`, and emissive glowing `spider_eyes.png` without bundling Mojang PNGs.
- **`GAP-SW-F2`:** In `Mc264Projectiles.handleSetInvulnTime`, set only `LivingEntity.damageCooldownTime` for `LivingEntity` (not `Entity.setInvulnerableTime`, which activates `Entity.isTemporarilyInvulnerable()` total immunity in `26.4.1`) so `QuickStrike` reduces hurt-resistance frames from 10 to 4 instead of extending immunity to 13 ticks.
- **`GAP-SW-F3`:** In `MarrowRangedItems.MarrowCrossbowItem.onUseTick`, dispatch `EV_FLAG_ITEM_USE_TICK` before `super.onUseTick` and return on cancel (matching `releaseUsing`) so aiming a charged crossbow does not play vanilla charging sounds and `Heavy`-trait crossbows can control load duration past 25 ticks.

## Verification

- **Build & checks (`snap-40b25370`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`):**
  - `marrow check . --strict-wiring`: passed (`0` violations).
  - `marrow test`: `17/17` passed.
  - `marrow fuse --compile --release --include-c-tags`: `5,269,760 B` (`blake3 86b7128226ea9e0a..`, `mcnt=553`, `mtag=624`, `mrcp2=531`, `mmdl=2470`, `mloc2=6612`, `0` warnings).
  - `marrow pack` + `marrow check <packed>.marrow --sandbox`: passed (`0` violations).
- **Live headless MC `26.4.1` E2E (`1,460/1,460` passed, `--headless --strict-input --strict-logs --require-runtime`):**
  - `01_core_gameplay_720p.json` (`snap-e7bb5f0f`, `relaunch=true`): `345/345`.
  - `02_ultrawide_1440p.json` (`snap-e7bb5f0f`, `3440x1440`, `guiScale: 3`): `77/77`.
  - `03_demo_audio_720p.json` (`snap-e7bb5f0f`, `--audio-wav`, `mean -26.6 dB` / `max -4.5 dB`): `533/533`.
  - `04_pillar_m_parity_720p.json` (`snap-e7bb5f0f`): `401/401`.
  - `05_accessories_coload_720p.json` (`snap-40b25370`, 2-mod co-load with `accessories` `v0.0.1`, after final `accessories_compat`, `QuickStrike` deferral, and `USE_HAND_STOP` fixes): `104/104`.

## Build and Test

```sh
marrow check . --strict-wiring
marrow test . --sdk <path-to-marrow-sdk> --db <temp-db>
marrow fuse --compile . -o out/spartanweaponry.clot --mc 26.4.1 --sdk <path-to-marrow-sdk> --db <temp-fuse-db> --release --include-c-tags
```

## License and Credits

- Licensed under [Apache-2.0](LICENSE). Upstream license preserved in [LICENSE-UPSTREAM](LICENSE-UPSTREAM), with attribution in [NOTICE](NOTICE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- Original mod, design, and assets by **ObliviousSpartan**, with art and weapon ideas by **xwerffx** and translations by upstream contributors.