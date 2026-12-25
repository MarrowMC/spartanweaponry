# Spartan Weaponry (Unofficial Marrow Port)

![Spartan Weaponry on standalone Marrow](docs/cover.webp)

An unofficial, clean-room [Marrow](https://marrowmc.com) port of [ObliviousSpartan/SpartanWeaponry](https://github.com/ObliviousSpartan/SpartanWeaponry) `3.2.1` (commit `e45342c53cd2c6fb185d149019fd326e4c1ac696`, `Apache-2.0`), written in Blood for unmodified vanilla Minecraft `26.4.1`.

> **Disclaimer:** This is an unofficial port. It is not made by, endorsed by, or affiliated with ObliviousSpartan or upstream contributors.
>
> **Status: `v0.0.1` (`60/60` parity rows done).** Requires Marrow `v0.3.10+` (post-`v0.3.9` `22ea7d81+`, `SDK_SCHEMA_HASH = 0xCFFF218DBBE7C501`). See [`PARITY.md`](PARITY.md) for the full 60-row matrix and 6 excluded Forge-only compat integrations.

## Features

- **Full 486-item catalog, 20 mob head blocks, and 18 projectile entities (`553` `MCNT` records):** 18 tiered melee weapon types across 18 materials (7 vanilla including copper, 11 `c:*` modded metals), clubs and cestus, 36 longbows and heavy crossbows, 72 throwing weapons, 11 arrows, 9 bolts, 8 quivers, 4 quiver upgrade parts, dynamite, weapon oil, 3 creative tabs, 1 mob effect, 3 particles, 20 sound events, 1 keybind (`I`), and 1 criterion trigger (`brew_oil`).
- **Custom projectiles and explosives (`MENB` v2):** Throwing knives, tomahawks, javelins, returning boomerangs (with bounce and `Collectorang` item-carrying), thrown daggers, material-textured arrows and bolts (including tipped, spectral with Glowing, and explosive arrows), and bouncing fused dynamite with `WorldWrite.explode`. Supports `Loyalty` (without `#minecraft:enchantable/trident`), `Propel`, `Razor's Edge`, `Incendiary`, `Lucky Throw`, `Hydrodynamic`, `Supercharge`, `Expanse`, `Sharpshooter`, `Piercing`, and `Multishot`.
- **Longbows, heavy crossbows, and custom crosshairs:** Real `ArrowItem`, `BowItem`, and `CrossbowItem` bases, conditional draw (`MITX_FLAG_EXPLICIT_START_USE`), cancellable `onUseTick` (no loading sounds while aiming; exact `Heavy`-trait load ticks such as 30 ticks on lead), exact 1-bolt conservation, and custom aiming crosshairs (`HUD_SUPPRESS_CROSSHAIR` + `local_player_use_state`) for heavy crossbows and throwing weapons (with `ammo/max` readout).
- **Melee traits and combat:** Zero-allocation trait math (`@budget(max_heap_allocs: 0)`), declarative `MIAM` attribute modifiers (Reach I/II, Sweep II/III ratio, Lightweight/Heavy), `MITX_FLAG_CAN_SWEEP` (Sweep II/III without `Sweeping Edge`), 50% `ArmorPiercing`, `QuickStrike` reduced hurt-resistance frames, `ShieldBreach` halberd, `BlockTransformer` battleaxe stripping, `BlocksAttacks` parrying dagger, attack-strength-gated Hammer Slam, and `ender_disruption` teleport blocking (`EFF_FLAG_PREVENT_TELEPORT`).
- **Weapon oils and Brewing Stand recipes:** 18 built-in oils plus 16 vanilla harmful potion oils, all 20 chained `marrow:custom_brewing` mixes, `spartanweaponry:brew_oil` advancement trigger on `PotionSlot.onTake`, 978 oiled models plus all 7 vanilla swords, and `EFFECT_APPLY_BYPASS_HURT_TIME` for instant potion oils.
- **Quivers, auto-collect, anvil combine, and optional `Accessories`:** 4/6/9/12-slot quivers backed by native `minecraft:container`, `.ItemPickup` auto-collect (plus throwing-weapon UUID merge), `.AnvilEval` throwing-weapon combine, `SmithingTemplateItem` (`quiver_compartment`) with cycling slot sprites, and optional `MarrowMC/accessories` `v0.0.1` back-slot IPC (no hard dependency; 3D worn quiver, auto-collect, auto-feed/stow, `I` keybind).
- **All 20 `MSKL` mob heads, creative variants, and world integration:** All 10 floor + 10 wall mob heads run on `BLOCK_BASE_SKULL`/`WALL_SKULL` (`MSKL`) with 16-way rotation, `StandingAndWallBlockItem`, `NOTE_BLOCK_SOUND`, `HEAD` wear in `F5`, tilted 4-part witch hat, and emissive glowing Enderman, Spider, and Cave Spider eyes (zero Mojang PNGs bundled). Full oil and tipped-ammo `CreativeModeTab` variants via `WorldRead.potion_list`/`potion_id`, `SPAWN_KIND_FINALIZE` mob weapon spawning, 531 recipes (including 22 `marrow:tag_smelting`/`tag_blasting`), 537 advancements, 57 villager trades, 9 enchantments, 4 damage types, 23 loot tables, and 7 locales.

## Verification (`snap-22ea7d81`, MC `26.4.1`)

- `marrow check . --strict-wiring`: passed (`0` violations).
- `marrow test`: `17/17` passed.
- `marrow fuse --compile --release`: `5,253,632 B` (`mcnt=553`, `mtag=624`, `mrcp2=531`, `mmdl=2464`, `mloc2=6612`, `320 c:*` tags via `include_c_tags: true`, `0` warnings).
- `marrow fuzz`:
  - CI seed `0x6D6172726F77` (`200` runs x `100` steps = `20,000` steps, `fault-rate 0.05`, `20/20` blocks): `0` traps, `0` violations.
  - High-fault seed `0x5357303031` (`200` runs x `100` steps = `20,000` steps, `fault-rate 0.25`, `20/20` blocks): `0` traps, `0` violations.
- Live headless MC `26.4.1` E2E (`1,476/1,476` passed, `--headless --strict-input --strict-logs --require-runtime`):
  - `01_core_gameplay_720p.json` (`relaunch=true`): `345/345`.
  - `02_ultrawide_1440p.json` (`3440x1440`, `guiScale: 3`): `77/77`.
  - `03_demo_audio_720p.json` (`--audio-wav`, `mean -27.5 dB` / `max -4.5 dB`): `533/533`.
  - `04_pillar_m_parity_720p.json`: `417/417`.
  - `05_accessories_coload_720p.json` (2-mod co-load with `MarrowMC/accessories` `v0.0.1`): `104/104`.

## Build and Test

```sh
marrow check . --strict-wiring
marrow test . --sdk <path-to-marrow-sdk> --db <temp-db>
marrow fuse --compile . -o out/spartanweaponry.clot --mc 26.4.1 --sdk <path-to-marrow-sdk> --db <temp-fuse-db> --release
```

## License and Credits

- Licensed under [Apache-2.0](LICENSE). Upstream license preserved in [LICENSE-UPSTREAM](LICENSE-UPSTREAM), with attribution in [NOTICE](NOTICE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- Original mod, design, and assets by **ObliviousSpartan**, with art and weapon ideas by **xwerffx** and translations by upstream contributors.