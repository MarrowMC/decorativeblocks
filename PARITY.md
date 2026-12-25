# Parity Manifest: `decorativeblocks`

- **Upstream:** `https://github.com/lilypuree/Decorative-Blocks`
- **Pinned branch / version:** `main` / `5.0.2` (Minecraft `1.20.4`, NeoForge + Fabric)
- **Pinned commit SHA:** `5775f8bb2c3fa57e041a2d40d377239e7c78d58d`
- **Upstream license:** `MIT` (`LICENSE.txt` blob `114c100bfda3c7162e521d691e9346b92e3e64ee`)
- **Mod ID / Blood package:** `decorativeblocks`
- **Minecraft resource namespace:** `decorative_blocks`
- **Target Minecraft / Marrow snapshot:** `26.4.1` / `snap-83aa8ee9` (`SDK_SCHEMA_HASH=0x5FFF3E4893EE68DA`)
- **Overall status:** `BLOCKED_ON_CORE` (0 `todo`, 0 stubs; blocked rows reference `DB-GAP-01`..`DB-GAP-06`)

> Note on wood types: upstream `5.0.2` (`VanillaWoodTypes.VANILLA`) contains 11 wood types: `oak`, `spruce`, `birch`, `jungle`, `acacia`, `dark_oak`, `mangrove`, `cherry`, `bamboo`, `crimson`, `warped`. `pale_oak` and `poplar` are not in upstream `5.0.2`. `bamboo` intentionally has no `bamboo_beam` (`DBBlocks.java:77`).

## Summary Counts

| Surface | Upstream `5.0.2` | Ported / Working | Blocked on Core | Notes |
| --- | ---: | ---: | ---: | --- |
| Blocks | 55 | 54 registered | 1 (`thatch`) | Plus shared block-metadata/physics gaps on existing blocks (`DB-GAP-05`) |
| Items | 53 | 53 registered | 0 | 52 block items + `blockstate_copy_item`; in-air switch/tooltips/fuel blocked |
| Fluids | 2 (1.20.4) -> 1 (26.4.1) | 1 `TBL_FLUID` def | 1 (`thatch`) | `26.4.1` unifies source + flowing into one `FlowingFluid` (`DB-GAP-01`) |
| Entities | 1 | 1 (`dummy_entity`) | 0 (partial) | Sitting/dismount/cleanup works live; non-living base in `DB-GAP-02` |
| Creative tabs | 1 | 1 | 0 | `decorative_blocks:general` (52 items, icon `brazier`); no vanilla tab appends upstream |
| Recipes | 55 | 55 | 0 | 52 shaped, 2 shapeless, 1 stonecutting |
| Loot tables | 52 (+3 `noLootTable`) | 54 | 1 (`thatch`) | 52 self-drop + 2 empty (`bonfire`, `soul_bonfire`) |
| Advancements | 54 | 54 | 0 | `dirt_from_rocky_dirt` has no upstream advancement |
| Tags | 41 | 40 active + 1 optional | 1 (`fluid/thatch`) | `fluid/thatch` marked `required: false` until `DB-GAP-01` |
| Client item defs (`26.4.1`) | 53 | 53 | 0 | Includes 22 `minecraft:select` `block_state` switched models |
| Blockstates / Models | 55 / 365 | 55 / 365 | 0 | Excluded 2 unused `oak_seat_post` leftovers |
| Textures / `.mcmeta` | 107 / 14 | 107 / 14 | 0 | Excluded 1 unused duplicate `item/soul_torch.png` |
| Translations | 12 | 12 | 0 | Added 3 missing `en_us.json` keys |
| Sounds (custom `.ogg`) | 0 | 0 | 0 | Uses vanilla sound events only |
| Keybinds (active) | 0 | 0 | 0 | `switch_item_state` is commented out in both Fabric and NeoForge upstream |
| Commands / GUIs / Worldgen | 0 / 0 / 0 | 0 / 0 / 0 | 0 | None upstream |
| GameRules / Config | 1 | 1 `.bcfg` mirror | 1 (`GameRule`) | `decorative_blocks:disable_thatch` (`DB-GAP-06`) |

## 1. Blocks (55)

| ID / Family | Count | Properties & Base | Hardness / Blast / Tool | Light / Layer / MapColor | Status |
| --- | ---: | --- | --- | --- | --- |
| `<wood>_beam` (all except `bamboo`) | 10 | `axis=x\|y\|z` (`BlockBase.Pillar`) | `1.2 / 1.2` / axe (no req) | `0` / solid / planks `MapColor` | `done` (sound/flammability: `blocked:DB-GAP-05`) |
| `<wood>_palisade` (all 11 woods) | 11 | `north,east,south,west,waterlogged` (`MarrowBlock.Waterlogged`) | `2.0 / 4.0` / axe | `0` / solid / planks `MapColor` | `done` (16-state `MSH2`, 16px outline, 24px collision, auto-connect; sync `updateShape`/sound/flammability/rotate/`isPathfindable`: `blocked:DB-GAP-05`) |
| `<wood>_seat` (all 11 woods) | 11 | `facing,attached,occupied,post,waterlogged` (`MarrowBlock.Waterlogged`) | `1.2 / 1.2` / axe | `0` / solid / planks `MapColor` | `done` (32-state `MSH2`, side-click CW facing, `attached`, sitting, lantern attach; sound/flammability/`isPathfindable`/`propagatesSkylightDown`/sync `updateShape`: `blocked:DB-GAP-05`) |
| `<wood>_support` (all 11 woods) | 11 | `facing,up(true),horizontal(big),vertical(small),waterlogged` | `1.2 / 1.2` / axe | `0` / solid / planks `MapColor` | `done` (72-state `MSH2`, `up=false -> horizontal=small`, single-hidden-arm axe toggle; 2-arm hit-Y & sneak+axe: `blocked:DB-GAP-03`; sound/flammability/`isPathfindable`/`propagatesSkylightDown`: `blocked:DB-GAP-05`) |
| `brazier` | 1 | `lit,waterlogged` (`MarrowBlock.Waterlogged`) | `3.0 / 3.0` / pickaxe | `15` when lit / cutout (verified) / `METAL` | `done` (place lit, shovel extinguish, F&S UP / fire charge relight, waterlog extinguish, exact `2..14` outline & `2.5..13.5` collision; default `lit=true`, `entityInside` burn, projectile/potion, `placeLiquid`, sound, `isBurningBlock`: `blocked:DB-GAP-05`; particles/crackle: `blocked:DB-GAP-06`) |
| `soul_brazier` | 1 | `lit,waterlogged` (`MarrowBlock.Waterlogged`) | `3.0 / 3.0` / pickaxe | `10` when lit / cutout (verified) / `METAL` | Same as `brazier` (`blocked:DB-GAP-05`, `blocked:DB-GAP-06`) |
| `chandelier` | 1 | none (`noCollision`, `replaceable`) | `0.3 / 0.3` / any | `15` / cutout (verified) / `NONE` | `done` (shape `2,0,2..14,12,14`; `PushReaction.DESTROY`/sound: `blocked:DB-GAP-05`; `smoke`+`flame` particles: `blocked:DB-GAP-06`) |
| `soul_chandelier` | 1 | none (`noCollision`, `replaceable`) | `0.3 / 0.3` / any | `11` / cutout (verified) / `NONE` | Same as `chandelier` (`soul_fire_flame`; `blocked:DB-GAP-05`, `blocked:DB-GAP-06`) |
| `bonfire` | 1 | none (no item, `noCollision`, `replaceable`, empty loot) | `0.0 / 0.0` / any | `15` / cutout (verified) / `FIRE` | `done` (shape `0,0,0..16,2,16`, empty collision, support-break pop, break extinguish sound; `ItemEntity` fire activation: `blocked:DB-GAP-04`; `entityInside` burn+ignite, `canSurvive`, `placeLiquid`, `HOOK_BLOCK_ATTACK`, `PushReaction.DESTROY`, sound, `isBurningBlock`: `blocked:DB-GAP-05`; particles/ambient sound: `blocked:DB-GAP-06`) |
| `soul_bonfire` | 1 | none (no item, `noCollision`, `replaceable`, empty loot) | `0.0 / 0.0` / any | `14` / cutout (verified) / `COLOR_CYAN` | Same as `bonfire` (`blocked:DB-GAP-04`, `blocked:DB-GAP-05`, `blocked:DB-GAP-06`) |
| `bar_panel` | 1 | `facing,half,open,powered,waterlogged` (`BlockBase.Trapdoor`, no default tags) | `5.0 / 5.0` / pickaxe | `0` / cutout (verified) / `METAL` | `done` (hand-open + iron trapdoor sound + redstone; explicit `BlockSetType.IRON` + `BlockSoundSets.METAL`: `blocked:DB-GAP-05`) |
| `lattice` | 1 | `facing,half,open,powered,waterlogged` (`BlockBase.Trapdoor`, no default tags) | `1.2 / 1.2` / axe | `0` / cutout (verified) / `WOOD` | `done` (hand-open + redstone; `BlockSoundSets.WOOD` + flammability `5/20`: `blocked:DB-GAP-05`) |
| `chain` (Big Chain) | 1 | `axis,waterlogged` (`MarrowBlock.Waterlogged`) | `4.3 / 4.3` / pickaxe | `0` / solid / `METAL` | `done` (X/Y/Z outline, `6..10` Y collision, `minecraft:climbable`; `BlockSoundSets.METAL` + `propagatesSkylightDown`: `blocked:DB-GAP-05`) |
| `stone_pillar` | 1 | `waterlogged` only (no `axis` upstream) | `1.5 / 6.5` / pickaxe | `0` / solid / `STONE` | `done` (shape `2,0,2..14,16,14`; `isPathfindable` + `propagatesSkylightDown`: `blocked:DB-GAP-05`) |
| `rocky_dirt` | 1 | none (opaque full cube) | `1.0 / 6.0` / shovel | `0` / solid / `DIRT` | `done` (`minecraft:dirt`; `BlockSoundSets.GRAVEL`: `blocked:DB-GAP-05`) |
| `thatch` | 1 | `level=0..15` (`LiquidBlock`) | `100.0 / 100.0` / none | `0` / solid fluid / `COLOR_YELLOW` | `blocked:DB-GAP-01` (not faked as a non-fluid block) |

## 2. Items (53) & Item Mechanics

| Feature | Count | Details | Status |
| --- | ---: | --- | --- |
| Standard block items | 30 | 9 standalone + 10 beams + 11 palisades, stack 64, in `decorative_blocks:general` | `done` |
| `SeatItem` (`<wood>_seat`) | 11 | Stack 64, `ITEM_STACKABLE_META`, `minecraft:block_state` `{post:"true"}` switched 3D icon (verified live), `on_item_action` cycle logic + `SimHost` test | `blocked:DB-GAP-03` (`MarrowBlockItem.use`), `blocked:DB-GAP-06` (Shift tooltip `wiki.decorative_blocks.seat`) |
| `SupportItem` (`<wood>_support`) | 11 | Stack 64, `ITEM_STACKABLE_META`, `minecraft:block_state` `{up:"false"}` switched 3D icon (verified live), `on_item_action` cycle logic + `SimHost` test | `blocked:DB-GAP-03` (`MarrowBlockItem.use`), `blocked:DB-GAP-06` (Shift tooltip `wiki.decorative_blocks.support.*`) |
| `blockstate_copy_item` | 1 | Stack 1, `CREATIVE_TAB_HIDDEN`, `ITEM_CONSUME_USE_ON_CLIENT`, sneak-copy / paste across all 16 upstream block families, persisted `DBMT` v1 `MCP1` table (verified live on `oak_beam`) | `done` (live copy/paste); `UPDATE_KNOWN_SHAPE` (`2\|16`) flag & Shift tooltip: `blocked:DB-GAP-06` |
| Furnace fuel burn times | 6 groups | `beams/palisades/seats/supports_that_burn` `300`, `chandeliers` `1600`, `lattice` `100` | `blocked:DB-GAP-06` (`DataComponents.COOKING_FUEL`) |

## 3. Fluids, Entities, Callbacks & Mixins

| Feature | Upstream Source | Status |
| --- | --- | --- |
| `thatch` fluid (`FlowingFluid`, `slopeFind=2`, `dropOff=4`, `tickDelay=8`, `canConvertToSource=false`, `canBeReplacedWith=false`, drape-down `spreadTo`, no bucket pickup, no push/swim/drown, `0xAC8D08` fog `0.25..1.0`, `FluidModel` still/flowing, `0.2x` fall damage, moving-player `grass.hit` sound, flammable `60/80`) | `ThatchFluid`, `ThatchBlock`, `DBFluidType`, `FogHelper`, `EventHandler` | `blocked:DB-GAP-01` |
| Shear `minecraft:hay_block` -> `thatch` source + `crop.break` (`1.2, 1.0`) + 1 durability wear | `Callbacks.shearThatch` | `blocked:DB-GAP-01`, `blocked:DB-GAP-06` |
| Right-click with `#minecraft:hoes` in air (`ClipContext.Fluid.SOURCE_ONLY`) to clear source `thatch` | `Callbacks.pickupThatch` | `blocked:DB-GAP-01` |
| `dummy_entity` seat anchor (spawn, mount, 26.4.1 `seat.y=0.25` alignment, sneak dismount cleanup, break cleanup, disconnect cleanup, non-saveable) | `DummyEntityForSitting`, `EmptyRenderer`, `SeatBlock` | `done` (verified live); non-living `Entity` base (`noPhysics`, invulnerable, `showVehicleHealth=false`) + `build.tooHigh` overlay check: `blocked:DB-GAP-02` |
| `SeatBlock` hanging lantern attach (all 10 `26.4.1` lanterns, Survival 1-consume, Creative 0-consume) | `SeatBlock.use` | `done` (verified live) |
| `Bonfire` / `Soul Bonfire` activation via `#decorative_blocks:bonfire_activators` (`blaze_powder`) burning in `fire` / `soul_fire` | `ItemEntityMixin` | `blocked:DB-GAP-04` |
| `Bonfire` left-click extinguish (`levelEvent(1009)`) | `Callbacks.onLeftClick` | `blocked:DB-GAP-05` (`HOOK_BLOCK_ATTACK`; break extinguish sound already wired) |
| `Brazier` burning-projectile relight & splash water potion extinguish | `BrazierBlock.onProjectileHit`, `EventHandler.onProjectileCollisionEvent` | `blocked:DB-GAP-05` |
| `WalkNodeEvaluator.isBurningBlock` for lit braziers and bonfires | `WalkNodeEvaluatorMixin` | `blocked:DB-GAP-05` |
| `FireBlock.setFlammable` (`5/20` non-nether wood + `lattice`, `60/80` `thatch`) | `DecorativeBlocksCommon`, `FireBlockInvoker` | `blocked:DB-GAP-05` |
| `decorative_blocks:disableThatch` gamerule (`decorative_blocks:disable_thatch` in `26.4.1`) | `CommonAPI.RULE_DISABLE_THATCH` | `blocked:DB-GAP-06` (`.bcfg` mirror `decorativeblocks.disable_thatch` implemented) |
| `DecorativeBlocksJEIPlugin` (`thatch` fluid info page `wiki.decorative_blocks.thatch`) | `DecorativeBlocksJEIPlugin` | `blocked:DB-GAP-01` (depends on `thatch` fluid) |
| Optional `soulfired` mod compat | `SoulFiredHelper` | N/A (external optional third-party mod not in Marrow) |

## 4. Data, Assets & Verification Receipts

- **Recipes (55):** `done` (all migrated to `26.4.1`, `mrcp2: 55` in `.clot`, 0 parse errors; `oak_beam`, `stone_pillar`, `brazier`, `torch_from_chandelier` verified via `/recipe give`).
- **Loot tables (54):** `done` (52 self-drop + 2 empty for `bonfire`/`soul_bonfire`).
- **Advancements (54):** `done` (all 54 migrated to `26.4.1` `conditions.recipes`, 0 orphans, 0 parse errors).
- **Tags (41):** `done` for 40 (`11` `decorative_blocks` block, `10` `decorative_blocks` item, `10` `minecraft` block including fixed `piglin_repellents.json` and boolean `replace: false` on `climbable`/`dirt`, `9` `minecraft` item); `decorative_blocks:tags/fluid/thatch.json` is `required: false` (`blocked:DB-GAP-01`).
- **Cutout rendering:** `done` (verified live on `26.4.1`; `SectionCompiler` selects `ChunkSectionLayer` per-quad via `BakedQuad.MaterialInfo.layer()` from sprite transparency, rendering `bonfire`, `soul_bonfire`, `brazier`, `soul_brazier`, `chandelier`, `soul_chandelier`, `bar_panel`, and `lattice` with crisp alpha cutout).
- **Unit & `SimHost` tests:** `10/10` passed (`marrow test`, including `@budget(max_heap_allocs: 0)`, `MCNT`/`MSH2` integrity, every-byte-flip and every-truncation `DBMT` v1 corruption tests, and `SimHost` lifecycle/conservation tests).
- **Live headless MC `26.4.1` E2E (`snap-83aa8ee9`):**
  - `tests/e2e/01_live_slice.json` (`1280x720`, `guiScale: 2`): `321/321` checks passed (`--strict-input --strict-logs --require-runtime`, 0 traps, 0 quarantined).
  - `tests/e2e/02_ultrawide_3440.json` (`3440x1440`, `guiScale: 3`): `132/132` checks passed.
  - Silent audio capture (`ALSOFT_DRIVERS=wave` + `ALSOFT_CONF`): `39.47 s`, `mean_volume: -36.0 dB`, `max_volume: -5.8 dB`.
  - Remaining pre-`SHIPPED` E2E gates (once core gaps land): save -> quit -> reload persistence scenario, real Survival hold-break drop check, `thatch` + `bonfire` + `support` axe + `SwitchableBlockItem` live checks, and recorded `decorativeblocks-demo.webm` + `.mp4` with inspected keyframes.
