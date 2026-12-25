# Parity Manifest: `decorativeblocks`

- **Upstream:** `https://github.com/lilypuree/Decorative-Blocks`
- **Pinned branch / version:** `main` / `5.0.2` (Minecraft `1.20.4`, NeoForge + Fabric)
- **Pinned commit SHA:** `5775f8bb2c3fa57e041a2d40d377239e7c78d58d`
- **Upstream license:** `MIT` (`LICENSE.txt` blob `114c100bfda3c7162e521d691e9346b92e3e64ee`)
- **Mod ID / Blood package:** `decorativeblocks`
- **Minecraft resource namespace:** `decorative_blocks`
- **Target Minecraft / Marrow snapshot:** `26.4.1` / `snap-58fc9a0b` (`marrow 0.3.7`, `SDK_SCHEMA_HASH=0x75E47FD5CE045EB3`, `ABI_SCHEMA_HASH=0x85489C13272F9C82`, `SDK_OP_COUNT=545`)
- **Overall status:** `SHIPPED` (`v0.0.1`, 100% functional parity; 0 `todo`, 0 `blocked`, 0 stubs)

> Note on wood types: upstream `5.0.2` (`VanillaWoodTypes.VANILLA`) contains 11 wood types: `oak`, `spruce`, `birch`, `jungle`, `acacia`, `dark_oak`, `mangrove`, `cherry`, `bamboo`, `crimson`, `warped`. `pale_oak` and `poplar` are not in upstream `5.0.2`. `bamboo` intentionally has no `bamboo_beam` (`DBBlocks.java:77`).

## Summary Counts

| Surface | Upstream `5.0.2` | Ported / Working | Remaining | Notes |
| --- | ---: | ---: | ---: | --- |
| Blocks | 55 | 55 | 0 | 54 `TBL_BLOCK` + 1 `MarrowLiquidBlock` (`thatch`) |
| Items | 53 | 53 | 0 | 52 block items + hidden `blockstate_copy_item` |
| Fluids | 2 (1.20.4) -> 1 (26.4.1) | 1 | 0 | Unified `26.4.1` `FlowingFluid` via `TBL_FLUID` + `MFLX` |
| Entities | 1 | 1 | 0 | `dummy_entity` (`MarrowPlainEntity`, non-living, `noPhysics`, invulnerable) |
| Creative tabs | 1 | 1 | 0 | `decorative_blocks:general` (52 items, icon `brazier`); no vanilla tab appends upstream |
| Recipes | 55 | 55 | 0 | 52 shaped, 2 shapeless, 1 stonecutting |
| Loot tables | 52 (+3 `noLootTable`) | 54 (+ `thatch` no-drop) | 0 | 52 self-drop + 2 empty (`bonfire`, `soul_bonfire`); `thatch` liquid block drops nothing |
| Advancements | 54 | 54 | 0 | `dirt_from_rocky_dirt` has no upstream advancement |
| Tags | 41 | 41 | 0 | All 41 required, including `decorative_blocks:tags/fluid/thatch.json` |
| Client item defs (`26.4.1`) | 53 | 53 | 0 | Includes 22 `minecraft:select` `block_state` switched models |
| Blockstates / Models | 55 / 365 | 55 / 365 | 0 | Excluded 2 unused `oak_seat_post` leftovers |
| Textures / `.mcmeta` | 107 / 14 | 107 / 14 (+ `icon.png`) | 0 | Excluded 1 unused duplicate `item/soul_torch.png`; copied `logo.png` to `icon.png` |
| Translations | 12 | 12 | 0 | Added 3 missing `en_us.json` keys |
| Sounds (custom `.ogg`) | 0 | 0 | 0 | Uses vanilla sound events only |
| Keybinds (active) | 0 | 0 | 0 | `switch_item_state` is commented out in both Fabric and NeoForge upstream |
| Commands / GUIs / Worldgen | 0 / 0 / 0 | 0 / 0 / 0 | 0 | None upstream |
| GameRules / Config | 1 | 1 (+ `.bcfg` mirror) | 0 | `decorative_blocks:disable_thatch` (`MGRL`, `MISC`, default `false`) |

## 1. Blocks (55)

| ID / Family | Count | Properties & Base | Hardness / Blast / Tool | Light / Layer / MapColor | Status |
| --- | ---: | --- | --- | --- | --- |
| `<wood>_beam` (all except `bamboo`) | 10 | `axis=x\|y\|z` (`BlockBase.Pillar`) | `1.2 / 1.2` / axe (no req) | `0` / solid / planks `MapColor` | `done` (per-wood `BlockSound`, `5/20` flammability + `MBLX_IGNITED_BY_LAVA` on non-nether woods) |
| `<wood>_palisade` (all 11 woods) | 11 | `north,east,south,west,waterlogged` (`MarrowBlock.Waterlogged`) | `2.0 / 4.0` / axe | `0` / solid / planks `MapColor` | `done` (16-state `MSH2`, 16px outline, 24px collision, auto-connect, `MBLX_NEIGHBOR_EVENT`, `MBLX_NOT_PATHFINDABLE`, per-wood sound & flammability) |
| `<wood>_seat` (all 11 woods) | 11 | `facing,attached,occupied,post,waterlogged` (`MarrowBlock.Waterlogged`) | `1.2 / 1.2` / axe | `0` / solid / planks `MapColor` | `done` (32-state `MSH2`, side-click CW facing, `attached`, sitting, lantern attach, `MBLX_NOT_PATHFINDABLE`, `MBLX_PROPAGATES_SKYLIGHT`, `MBLX_NEIGHBOR_EVENT`, per-wood sound & flammability) |
| `<wood>_support` (all 11 woods) | 11 | `facing,up(true),horizontal(big),vertical(small),waterlogged` | `1.2 / 1.2` / axe | `0` / solid / planks `MapColor` | `done` (72-state `MSH2`, `up=false -> horizontal=small`, exact hit-Y axe big/small toggle, sneak+axe hide/unhide, `MBLX_NOT_PATHFINDABLE`, `MBLX_PROPAGATES_SKYLIGHT`, per-wood sound & flammability) |
| `brazier` | 1 | `lit,waterlogged` (`MarrowBlock.Waterlogged`) | `3.0 / 3.0` / pickaxe | `15` when lit / cutout / `METAL` | `done` (`MBLX_DEFAULT_LIT`, `MBLX_WATER_EXTINGUISHES`, `MBLX_PROJECTILE_RELIGHT`, `MBLX_BURNING_PATH`, `MBLX_NOT_PATHFINDABLE`, `entityInside`/`stepOn` burn, shovel extinguish, F&S UP / fire charge relight, splash water potion & water-bucket extinguish, metal sound, `smoke`/`lava` particles & crackle, exact `2..14` outline & `2.5..13.5` collision) |
| `soul_brazier` | 1 | `lit,waterlogged` (`MarrowBlock.Waterlogged`) | `3.0 / 3.0` / pickaxe | `10` when lit / cutout / `METAL` | `done` (same as `brazier`, with `soul` particles) |
| `chandelier` | 1 | none (`noCollision`, `replaceable`) | `0.3 / 0.3` / any | `15` / cutout / `NONE` | `done` (shape `2,0,2..14,12,14`, `PUSH_POPPED`, wood sound, `smoke` + `flame` particles on all 4 torches) |
| `soul_chandelier` | 1 | none (`noCollision`, `replaceable`) | `0.3 / 0.3` / any | `11` / cutout / `NONE` | `done` (same as `chandelier`, with `soul_fire_flame` particles) |
| `bonfire` | 1 | none (no item, `noCollision`, `replaceable`, empty loot) | `0.0 / 0.0` / any | `15` / cutout / `FIRE` | `done` (shape `0,0,0..16,2,16`, empty collision, `SUPPORT_STURDY_BELOW`, `PUSH_POPPED`, `MBLX_BURNING_PATH`, `MBLX_ENTITY_INSIDE_EVENT` burn+ignite, `MBLX_WATER_EXTINGUISHES` + `block_changes` water extinguish, `BLK_ATTACK_INTERACT` left-click extinguish, wool sound, `large_smoke` particles & ambient fire sound; see P2 note below) |
| `soul_bonfire` | 1 | none (no item, `noCollision`, `replaceable`, empty loot) | `0.0 / 0.0` / any | `14` / cutout / `COLOR_CYAN` | `done` (same as `bonfire`, ignited from `minecraft:soul_fire`) |
| `bar_panel` | 1 | `facing,half,open,powered,waterlogged` (`BlockBase.Trapdoor`, no default tags) | `5.0 / 5.0` / pickaxe | `0` / cutout / `METAL` | `done` (hand-open + iron trapdoor sound + redstone, `MBLX_BLOCK_SET_IRON`, metal sound) |
| `lattice` | 1 | `facing,half,open,powered,waterlogged` (`BlockBase.Trapdoor`, no default tags) | `1.2 / 1.2` / axe | `0` / cutout / `WOOD` | `done` (hand-open + redstone, wood sound, `5/20` flammability) |
| `chain` (Big Chain) | 1 | `axis,waterlogged` (`MarrowBlock.Waterlogged`) | `4.3 / 4.3` / pickaxe | `0` / solid / `METAL` | `done` (X/Y/Z outline, `6..10` Y collision, `minecraft:climbable`, metal sound, `MBLX_PROPAGATES_SKYLIGHT`) |
| `stone_pillar` | 1 | `waterlogged` only (no `axis` upstream) | `1.5 / 6.5` / pickaxe | `0` / solid / `STONE` | `done` (shape `2,0,2..14,16,14`, stone sound, `MBLX_NOT_PATHFINDABLE`, `MBLX_PROPAGATES_SKYLIGHT`) |
| `rocky_dirt` | 1 | none (opaque full cube) | `1.0 / 6.0` / shovel | `0` / solid / `DIRT` | `done` (`minecraft:dirt`, gravel sound) |
| `thatch` | 1 | `level=0..15` (`MarrowLiquidBlock` via `TBL_FLUID` + `MFLX`) | `100.0 / 100.0` / none | `0` / untinted fluid / see P2 note | `done` (flowing/draping `thatch_still` & `thatch_flowing`, `MFLX_NO_TINT`, `MFLX_DRAPE_DOWN_ONLY`, `MFLX_NO_BUCKET_PICKUP`, `MFLX_NO_PUSH`, `0xAC8D08` fog `0.25..1.0`, `0.2x` fall distance, moving-player `grass.hit` sound, `60/80` flammability) |

## 2. Items (53) & Item Mechanics

| Feature | Count | Details | Status |
| --- | ---: | --- | --- |
| Standard block items | 30 | 9 standalone + 10 beams + 11 palisades, stack 64, in `decorative_blocks:general` | `done` |
| `SeatItem` (`<wood>_seat`) | 11 | Stack 64, `ITEM_STACKABLE_META`, in-air sneak-right-click toggle, `minecraft:block_state` `{post:"true"}` switched 3D icon, Shift hover tooltip (`wiki.decorative_blocks.seat`) | `done` |
| `SupportItem` (`<wood>_support`) | 11 | Stack 64, `ITEM_STACKABLE_META`, in-air sneak-right-click toggle, `minecraft:block_state` `{up:"false"}` switched 3D icon, Shift hover tooltip (`wiki.decorative_blocks.support.*`) | `done` |
| `blockstate_copy_item` | 1 | Stack 1, `CREATIVE_TAB_HIDDEN`, `ITEM_CONSUME_USE_ON_CLIENT`, sneak-copy / paste across all 16 upstream block families, `set_block_flags` `UPDATE_KNOWN_SHAPE` (`2\|16`) with paste guard, persisted `DBMT` v1 `MCP1` table, localized Shift hover tooltip | `done` |
| Furnace fuel burn times (`MITX` `COOKING_FUEL`) | 6 groups | Non-nether `beams`/`palisades`/`seats`/`supports` `300`, `chandeliers` `1600`, `lattice` `100` (nether woods `0`) | `done` |

## 3. Fluids, Entities, Callbacks & Mixins

| Feature | Upstream Source | Status |
| --- | --- | --- |
| `thatch` fluid (`FlowingFluid`, `slopeFind=2`, `dropOff=4`, `tickDelay=8`, `canConvertToSource=false`, drape-down `MFLX_DRAPE_DOWN_ONLY`, no bucket pickup, no push/swim/drown, `0xAC8D08` fog `0.25..1.0`, untinted still/flowing textures, `0.2x` fall damage, moving-player `grass.hit` sound, flammable `60/80`) | `ThatchFluid`, `ThatchBlock`, `DBFluidType`, `FogHelper`, `EventHandler` | `done` |
| Shear `minecraft:hay_block` -> `thatch` source + `crop.break` (`1.2, 1.0`) + 1 Survival durability wear (respects `disable_thatch`) | `Callbacks.shearThatch` | `done` |
| Right-click with `#minecraft:hoes` in air (source-only raycast) to clear source `thatch` | `Callbacks.pickupThatch` | `done` |
| `dummy_entity` seat anchor (`MarrowPlainEntity`, `ENT_NON_LIVING \| ENT_NO_PHYSICS \| ENT_INVULNERABLE \| ENT_NO_GRAVITY \| ENT_FIRE_IMMUNE \| ENT_RIDEABLE`, `seat.y=0.25` + `SEAT_ENTITY_Y_OFFSET=0.25` for `26.4.1` `Avatar.DEFAULT_VEHICLE_ATTACHMENT`, zero vehicle hearts, zero `build.tooHigh`, sneak dismount / break / disconnect / reload cleanup) | `DummyEntityForSitting`, `EmptyRenderer`, `SeatBlock` | `done` |
| `SeatBlock` hanging lantern attach (all 10 `26.4.1` lanterns, Survival 1-consume, Creative 0-consume, safe against pre-ingest `BEV_NEIGHBOR_CHANGED` mirror reads) | `SeatBlock.use` | `done` |
| `Bonfire` / `Soul Bonfire` activation via `#decorative_blocks:bonfire_activators` (`blaze_powder`) burning in `fire` / `soul_fire` (`HOOK_COMBAT_DAMAGE`) | `ItemEntityMixin` | `done` |
| `Bonfire` left-click extinguish (`HOOK_BLOCK_ATTACK` + extinguish sound) | `Callbacks.onLeftClick` | `done` |
| `Brazier` burning-projectile relight & splash water potion / water-bucket extinguish | `BrazierBlock.onProjectileHit`, `EventHandler.onProjectileCollisionEvent` | `done` |
| `WalkNodeEvaluator.isBurningBlock` for lit braziers and bonfires (`MBLX_BURNING_PATH`) | `WalkNodeEvaluatorMixin` | `done` |
| `FireBlock.setFlammable` (`5/20` non-nether wood + `lattice`, `60/80` `thatch`) | `DecorativeBlocksCommon`, `FireBlockInvoker` | `done` |
| `decorative_blocks:disableThatch` gamerule (`decorative_blocks:disable_thatch` in `26.4.1`, `MGRL`, plus `.bcfg` mirror `decorativeblocks.disable_thatch`) | `CommonAPI.RULE_DISABLE_THATCH` | `done` |
| `DecorativeBlocksJEIPlugin` (`thatch` fluid info page `wiki.decorative_blocks.thatch`) | `DecorativeBlocksJEIPlugin` | N/A (optional external JEI plugin; `wiki.decorative_blocks.thatch` translation key is preserved in `lang/*.json`) |
| Optional `soulfired` mod compat | `SoulFiredHelper` | N/A (external optional third-party mod not in Marrow) |

## 4. Intentional Adjustments & Minor Deferred P2 Notes

- **Flint and steel durability on brazier relight:** Relighting an unlit brazier with `minecraft:flint_and_steel` consumes 1 durability in Survival via `damage_player_item`. Upstream `BrazierBlock.use` did not damage flint and steel; this matches vanilla flint-and-steel expectations.
- **Localized copy-tool tooltip:** `blockstate_copy_item`'s Shift tooltip resolves `block.<ns>.<path>` to its display name (for example, `Copied: Oak Beam`) instead of rendering a raw translation key.
- **Non-player block placement preservation:** `on_block_place` only applies player placement-state overrides when `ev.player_id != 0 && ev.item_hash == ev.block_hash`, so `/setblock`, `/fill`, `/clone`, and structures keep their explicit blockstate properties (including in singleplayer where the runtime fills `player_id` from `HF_LOCAL_PLAYER_ENTITY`).
- **Ambient emitter persistence:** Ambient particles and crackle/fire sounds are driven from a persisted, checksummed `DBEM` v1 blob (`SAVE_KEY_EMITTERS`, max 1024 entries, self-healing, populated on `on_block_place`, `on_combat_damage`, `block_changes`, and `BEV_RANDOM_TICK`) using `spawn_particle` with `count = 0` for exact velocity within 32 blocks of a player.
- **Deferred P2 (`bonfire` `LiquidBlockContainer`):** `bonfire` and `soul_bonfire` are non-waterloggable, so `MarrowBlock` does not expose `LiquidBlockContainer.placeLiquid` directly; water replacement is handled via `MBLX_WATER_EXTINGUISHES` plus `block_changes` extinguish sound and smoke.
- **Deferred P2 (`thatch` map color):** `Mc264Fluids` currently assigns `MapColor.WATER` to `MarrowLiquidBlock` on filled in-game maps rather than `MapColor.COLOR_YELLOW`. In-world rendering is unaffected and uses untinted golden `thatch_still`/`thatch_flowing` textures (`MFLX_NO_TINT`) with `0xAC8D08` submerged fog.

## 5. Data, Assets & Verification Receipts (`snap-58fc9a0b`)

- **Static checks & release fuse:**
  - `marrow check . --strict-wiring`: passed (`1` package, `7` edges, `0` cycles, `0` upward deps, `0` violations).
  - `marrow fuse --compile --release . --mc 26.4.1`: passed (`0` warnings, `assets: 814`, `mtag: 41`, `mrcp2: 55`, `mmdl: 420`, `mloc2: 724`, `mcnt: 121`, `bwin_bytes: 348160`, `bytes: 1439808`, `blake3: ff85c9577b4040f0d2fbd3ba842562f89406b59f588240b109235e4255599187`).
- **Unit & `SimHost` tests (`marrow test`):** `15/15` passed (`0` failed, `0` skipped, `0` refused), covering `MCNT`/`MSH2`/`MBLX`/`MFLX`/`MITX`/`MGRL`/sound/`MarrowPlainEntity` integrity, `@budget(max_heap_allocs: 0)` hot paths, blockstate parser edge cases, support truth table, `DBMT` v1 and `DBEM` v1 round-trip + corruption rejection, thatch shearing/gamerule/hoe pickup, bonfire activation/attack/water extinguish, seat lifecycle/lantern attach, and Shift tooltips.
- **Live headless Minecraft `26.4.1` E2E (`--headless --strict-input --strict-logs --require-runtime`, 0 traps, 0 quarantined):**
  - `tests/e2e/01_live_slice.json` (`1280x720`, `guiScale: 2`, `relaunch=true` save/quit/reload): `572/572` checks passed (`95,075 ms`).
  - `tests/e2e/02_ultrawide_3440.json` (`3440x1440`, `guiScale: 3`): `152/152` checks passed (`33,016 ms`).
  - Golden snapshots stored in `tests/e2e/golden/` (6 PNGs: creative tab, support Shift tooltip, all 11 wood sets, seated Survival F5, draping thatch roof, submerged thatch fog).
- **Silent audio & demo video capture (`--audio-wav` via OpenAL Soft wave driver):**
  - Raw `decorativeblocks-demo.wav`: `69.50 s`, `mean_volume: -37.8 dB`, `max_volume: -4.8 dB` (`ffmpeg volumedetect`).
  - Muxed `decorativeblocks-demo.webm` (VP9 `yuv420p` + Opus, `1280x720`, `23.33 s`, `3,986,712` bytes; trimmed audio `mean_volume: -37.3 dB`, `max_volume: -4.9 dB`) and `decorativeblocks-demo.mp4` (H.264 `yuv420p` + AAC, `4,586,374` bytes).
  - Note on demo capture script: all 280 sequential gameplay frames and audio captured cleanly (`799/800` steps; the single non-200 was a preamble `POST /wait {"ticks": 110}` returning HTTP `408` past the single-call wait timeout before frame 1, after which the thatch roof was already fully draped).
