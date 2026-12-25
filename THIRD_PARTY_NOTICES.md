# Third-Party Notices

This repository is an **unofficial Marrow port** of **Spartan Weaponry**. It is not made by, endorsed by, or affiliated with the upstream authors or Mojang Studios.

## Upstream Source

- **Project:** Spartan Weaponry (`spartanweaponry`)
- **Repository:** https://github.com/ObliviousSpartan/SpartanWeaponry
- **Modrinth:** https://modrinth.com/mod/spartan-weaponry
- **CurseForge:** https://www.curseforge.com/minecraft/mc-mods/spartan-weaponry
- **Pinned branch / version:** `1.20.1` (`3.2.1`; upstream publishes no GitHub tags or releases)
- **Pinned commit SHA:** `e45342c53cd2c6fb185d149019fd326e4c1ac696` (2025-08-03)
- **License:** Apache License 2.0 (`Apache-2.0`), verbatim copy in `LICENSE-UPSTREAM`
- **Upstream `LICENSE` blob SHA:** `261eeb9e9f8b2b4b0d119366dda99c6fd7d35c64`
- **Upstream `NOTICE` file:** None present in the pinned commit.
- **Nested license / credit files:** None present in the pinned commit; zero bundled `.ogg` audio files (all 20 events in `sounds.json` reference vanilla Minecraft sound assets at runtime).

## Upstream Credits

- **ObliviousSpartan:** Original author of Spartan Weaponry.
- **xwerffx:** Weapon ideas and most of the art.
- **Translators:** `alexvirgo13` (Spanish), `Samlegamer` (French), `MrMikeForDev` (Chinese), `SplashedTomato` (Russian), and upstream `pt_br` / `es_mx` contributors.
- **Inspiration:** Balkon's WeaponMod (credited in upstream `README.md`).

## Imported vs. Excluded Upstream Files

- **Imported (Apache-2.0, migrated to Minecraft `26.4.1` where required):**
  - `assets/spartanweaponry/textures/{item,item/coating,entity/projectiles,mob_effect,model,particle,slots}/*.png`
  - `assets/spartanweaponry/textures/gui/crosshairs.png`
  - `assets/spartanweaponry/icon.png` (128x128 RGBA square icon composited via nearest-neighbor scaling from upstream Apache-2.0 `textures/item/diamond_greatsword.png` and horizontally flipped `textures/item/diamond_halberd.png` on a dark-slate beveled tile, replacing the non-square 512x150 `logo.png` banner for Mod Menu compatibility)
  - `assets/spartanweaponry/models/item/**` (Forge `loader` and `overrides` stripped; `*_oiled` 2-layer models and `assets/spartanweaponry/items/*.json` generated; `pike` third-person scale clamped from `4.5` to `4.0`)
  - `assets/spartanweaponry/sounds.json`, `assets/spartanweaponry/particles/*.json`
  - `assets/spartanweaponry/lang/{en_us,es_es,es_mx,fr_fr,pt_br,ru_ru,zh_cn}.json` (with `26.4.1` additions and punctuation normalization)
  - `data/spartanweaponry/{recipe,loot_table,advancement,damage_type,tags}/**` and `data/c/tags/**` (migrated from `1.20.1` Forge schemas to `26.4.1` vanilla and Marrow schemas)
- **Excluded:**
  - All upstream Java source, Gradle build scripts, Forge metadata, `accesstransformer.cfg`, and `spartanweaponry.mixins.json` (replaced with clean-room Blood code).
  - `textures/gui/quiver_{small,medium,large,huge}.png` and `textures/gui/tooltip/quiver.png` (excluded to avoid bundling vanilla-derived container sheets; rebuilt with Marrow's native `kit_vanilla` 9-slice bevels and `TooltipCmdBuilder`).
  - `textures/entity/skull/{drowned_head,enderman_head,stray_skull}.png` (excluded; all 10 mob head models reference vanilla Minecraft `26.4.1` `minecraft:entity/*` textures directly at runtime through `assets/minecraft/atlases/blocks.json` without bundling any Mojang textures).
  - Third-party Forge-only compat data (`data/spartanweaponry/recipes/compat/{apotheosis,jeed}/`, `data/spartanweaponry/weapon_attributes/`, `data/curios/`, `data/forge/`, `shouldersurfing_plugin.json`). Optional wearable quiver support targets `MarrowMC/accessories` (`data/accessories/tags/item/back.json` and `accessories.api.v1`).
