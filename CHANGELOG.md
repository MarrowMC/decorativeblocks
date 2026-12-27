# Changelog

All notable changes to `decorativeblocks` (unofficial Marrow port of Decorative Blocks) are documented here.

## 2026-12-27 v0.0.2

### Highlights

- Hoes clear thatch again on Marrow `v0.3.17` and newer. ([#2](https://github.com/MarrowMC/decorativeblocks/pull/2))
- Requires Marrow `v0.3.17`.

**Full Changelog**: https://github.com/MarrowMC/decorativeblocks/compare/v0.0.1...v0.0.2

## 2026-12-25 v0.0.1

### Highlights

- **Full Decorative Blocks 5.0.2 Port**: You can now build with all 55 blocks and 53 items from `lilypuree/Decorative-Blocks` `5.0.2` on standalone vanilla Minecraft `26.4.1`, including all 11 wood sets, 55 recipes, 54 loot tables, 54 advancements, 41 tags, and 12 translations. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))
- **Flowing, Draping Thatch Roofs**: Shear any `minecraft:hay_block` to release flowing `decorative_blocks:thatch` that drapes down roofs with golden `0xAC8D08` submerged fog and softened fall damage. Clear source thatch with any hoe, or turn shearing off with `/gamerule decorative_blocks:disable_thatch true`. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))
- **Sittable Seats Without HUD Clutter**: Right-click any of the 11 wooden seats with an empty hand to sit cleanly on a non-living, invisible anchor with no vehicle hearts and no spurious height-limit warning, and hang any lantern underneath. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))
- **Living Bonfires, Braziers, and Chandeliers**: Toss `minecraft:blaze_powder` into fire or soul fire to ignite a roaring bonfire or soul bonfire, and extinguish or relight braziers with shovels, water, splash potions, flint and steel, fire charges, or burning projectiles, complete with ambient particles and sounds. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))
- **Switchable Items, Axe-Shaped Supports, and Shift Tooltips**: Sneak-right-click seats or supports in air to flip their placed variant and 3D icon, shape support arms with an axe (or sneak-axe to hide a side), and hold Shift for usage tooltips on seats, supports, and the Blockstate Copy Tool. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))

### Blocks & Fluids

#### Improvements

- Added all 11 upstream wood sets (`oak`, `spruce`, `birch`, `jungle`, `acacia`, `dark_oak`, `mangrove`, `cherry`, `bamboo`, `crimson`, `warped`): 10 beams (no bamboo beam, matching upstream), 11 auto-connecting palisades with 1.5-block collision, 11 seats, and 11 supports with exact 72-state shapes, plus bar panels, lattices, climbable big chains, stone pillars, and rocky dirt. ([`2466816`](https://github.com/MarrowMC/decorativeblocks/commit/2466816eaa10de452534dedecc5087b7a4736460))
- Added `decorative_blocks:thatch` as a unified `26.4.1` flowing fluid and paired liquid block with untinted still/flowing textures, drape-down spreading, `0xAC8D08` submerged fog (`0.25..1.0`), `0.2x` fall distance, `grass.hit` movement sound, `60/80` flammability, no bucket pickup, no fluid push, hay-bale shearing (1 durability in Survival), hoe source pickup, and the `decorative_blocks:disable_thatch` game rule. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))
- Added per-block sound sets, non-nether wood and lattice flammability (`5/20`), piston destroy reactions on chandeliers and bonfires, iron block-set behavior on bar panels, skylight propagation, pathfinding blockers, and burning-block pathfinding flags on lit braziers and bonfires. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))
- Added bonfire and soul bonfire ignition when `#decorative_blocks:bonfire_activators` (`minecraft:blaze_powder`) burns in fire or soul fire, plus left-click and water extinguishing, sturdy-below survival checks, and contact burn damage. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))
- Added default-lit braziers and soul braziers with contact burn damage, shovel/water-bucket/splash-water-potion extinguishing, flint and steel (1 durability in Survival), fire charge, and burning-projectile relighting. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))
- Added ambient smoke, flame, soul, and lava-spark particles plus crackle and fire sounds for braziers, chandeliers, and bonfires, persisted across world reloads in a checksummed `DBEM` v1 emitter table. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))
- Added exact hit-Y axe toggling (big/small) and sneak-axe arm hiding on all 11 wooden supports. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))

#### Bug fixes

- Preserved explicit blockstate properties on non-player placements (`/setblock`, `/fill`, `/clone`, and structures) so unlit braziers and oriented or post seats are not overwritten in singleplayer. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))
- Prevented newly attached hanging lanterns under seats from popping off during synchronous neighbor updates before chunk-mirror ingestion finishes. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))

### Seats & Entities

#### Improvements

- Added `decorative_blocks:dummy_entity` seat mounting, sneak dismount, block-break and disconnect cleanup, and hanging lantern attachment for all 10 `26.4.1` lanterns. ([`2466816`](https://github.com/MarrowMC/decorativeblocks/commit/2466816eaa10de452534dedecc5087b7a4736460))
- Switched `dummy_entity` to a non-living, `noPhysics`, invulnerable, non-saveable `MarrowPlainEntity` aligned to `26.4.1` seated rider offsets so Survival players see `Press Left Shift to dismount` with zero vehicle hearts and no `build.tooHigh` message. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))

### Items, Data & Assets

#### Improvements

- Added the `Decorative Blocks` creative tab (52 items, brazier icon), hidden `decorative_blocks:blockstate_copy_item` with persisted `DBMT` v1 state, 53 `26.4.1` client item definitions, 55 recipes, 54 loot tables, 54 advancements, 41 tags, and 12 translations. ([`2466816`](https://github.com/MarrowMC/decorativeblocks/commit/2466816eaa10de452534dedecc5087b7a4736460))
- Added in-air sneak-right-click state switching for all 11 seats (`post`) and 11 supports (`up`) with matching 3D item icons, `UPDATE_KNOWN_SHAPE` pasting for `blockstate_copy_item`, and Shift hover tooltips (including localized `Copied: <Block>` names). ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))
- Added `COOKING_FUEL` furnace burn times: `300` ticks for non-nether wood beams, palisades, seats, and supports, `1600` ticks for chandeliers, and `100` ticks for lattices. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))
- Added `assets/decorative_blocks/icon.png` (from upstream `logo.png`), catalog metadata in `marrow.blood`, and marked `decorative_blocks:thatch` as required in `data/decorative_blocks/tags/fluid/thatch.json`. ([#1](https://github.com/MarrowMC/decorativeblocks/pull/1))

*Unofficial Marrow port of [lilypuree/Decorative-Blocks](https://github.com/lilypuree/Decorative-Blocks) `5.0.2` (MIT, by Lilypuree and Stohun). Requires Marrow `v0.3.8+` (post-`v0.3.7` `58fc9a0b+`, `SDK_SCHEMA_HASH = 0x75E47FD5CE045EB3`).*

**Full Changelog**: https://github.com/MarrowMC/decorativeblocks/commits/v0.0.1
