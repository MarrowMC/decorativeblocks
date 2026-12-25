# Third-Party Notices

`decorativeblocks` is an **unofficial Marrow port** of **Decorative Blocks** for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with the upstream authors.

## Upstream Project

- **Name:** Decorative Blocks
- **Authors:** Lilypuree, Stohun (models and textures credited to Stohun in upstream `mods.toml` and model metadata)
- **Repository:** https://github.com/lilypuree/Decorative-Blocks
- **Pinned branch:** `main` (upstream version `5.0.2`, targeting Minecraft `1.20.4`; note that the `1.20` branch at `2f16a7025df194c7d5bb922d46d14a77c45dd35f` contains unresolved merge conflict markers from an unreleased WIP sync and was not used)
- **Pinned commit SHA:** `5775f8bb2c3fa57e041a2d40d377239e7c78d58d`
- **License:** MIT License (`Copyright (c) 2021 lilypuree`)
- **Upstream license file:** `LICENSE.txt` (git blob SHA `114c100bfda3c7162e521d691e9346b92e3e64ee`), preserved verbatim in [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM).

## License & Asset Audit

- **Nested license files:** None. Only root `LICENSE.txt` exists in the pinned tree; `fabric.mod.json`, `mods.toml`, and `gradle.properties` all declare `MIT`.
- **Audio / fonts / GUI sheets:** None bundled upstream (0 `.ogg` files, 0 fonts, 0 GUI textures; all sounds reference vanilla Minecraft sound events).
- **Mojang-derived art check:** All 108 upstream PNGs were SHA-256-compared against `minecraft-26.4.1-client.jar` (`assets/minecraft/textures/*.png`) with 0 exact matches. Potentially similar textures (`block/torch.png`, `block/soul_torch.png`, `block/torch_1.png`, `block/rocky_dirt.png`, `block/fire.png`, `block/soul_fire.png`) were also checked via PSNR (14.2-15.8 dB vs vanilla) and visually inspected at 8x nearest-neighbor scale; all are original upstream art.
- **Mod icon:** Upstream `logo.png` (MIT, from the pinned commit) was copied verbatim to `assets/decorative_blocks/icon.png` for Marrow catalog metadata.
- **Code:** All `.blood` files in this repository are clean-room Blood implementations written for Marrow under the MIT License ([`LICENSE`](LICENSE)).

## Excluded / Migrated Upstream Resource Files

Three unused upstream files were omitted during migration to Minecraft `26.4.1`:
- `assets/decorative_blocks/blockstates/oak_seat_post.json` (unused leftover; no `oak_seat_post` block is registered)
- `assets/decorative_blocks/models/item/oak_seat_post.json` (unused leftover)
- `assets/decorative_blocks/textures/item/soul_torch.png` (unused byte-identical duplicate of `assets/decorative_blocks/textures/block/soul_torch.png`)

Format migrations for Minecraft `26.4.1`:
- Added 53 client item definitions under `assets/decorative_blocks/items/*.json` (using `minecraft:select` on `minecraft:block_state` for the 11 `*_seat` and 11 `*_support` switched models, and pointing `blockstate_copy_item.json` at `decorative_blocks:item/blockstate_copy_tool`).
- Removed legacy `overrides` arrays from the 22 `models/item/*_{seat,support}.json` files and the legacy `thirdperson` display key from `models/item/stone_pillar.json`.
- Added missing `en_us.json` keys `item.decorative_blocks.blockstate_copy_item`, `entity.decorative_blocks.dummy_entity`, and `gamerule.decorative_blocks.disable_thatch`.
- Moved `data/` directories to singular `26.4.1` paths (`recipe/`, `loot_table/`, `advancement/`, `tags/block/`, `tags/item/`, `tags/fluid/`).
- Migrated 55 recipes to `26.4.1` ingredient/result syntax and 54 recipe-unlock advancements (`conditions.recipes`, single-item predicate strings, removed `sends_telemetry_event`).
- Added empty loot tables for `bonfire` and `soul_bonfire` (matching upstream `noLootTable()`).
- Fixed string `"replace": "false"` to boolean `false` in `minecraft:climbable` and `minecraft:dirt`, renamed upstream's misspelled `piglin_repellants.json` to `piglin_repellents.json`, and migrated `data/decorative_blocks/tags/fluid/thatch.json` to `26.4.1`'s unified `FlowingFluid` ID (`decorative_blocks:thatch`, required).
