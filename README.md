# Decorative Blocks (Unofficial Marrow Port)

An **unofficial Marrow port** of [Decorative Blocks](https://github.com/lilypuree/Decorative-Blocks) `5.0.2` (by Lilypuree and Stohun, MIT) written in clean-room Blood for standalone vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with the upstream authors.

![Decorative Blocks thatched cottage showcase](docs/cover.webp)

## Status

**Released (`v0.0.1`, pre-release).** Full functional parity with upstream `5.0.2` (`5775f8bb`) on standalone vanilla Minecraft `26.4.1` (requires Marrow `v0.3.8+` / post-`v0.3.7` `58fc9a0b+`, `SDK_SCHEMA_HASH = 0x75E47FD5CE045EB3`).

- `marrow check . --strict-wiring`: `0` violations.
- `marrow test`: `15/15` unit and `SimHost` tests passed.
- Live headless Minecraft `26.4.1` E2E: `572/572` at `1280x720` (`guiScale: 2`, with save/quit/relaunch) and `152/152` at `3440x1440` (`guiScale: 3`), strict input and strict logs, zero traps.
- See [`PARITY.md`](PARITY.md) for the full row-by-row parity matrix and minor P2 notes, and [`CHANGELOG.md`](CHANGELOG.md) for release notes.

## Included Content

- **Namespace:** `decorative_blocks` (mod ID / Blood package: `decorativeblocks`)
- **11 wood sets** (`oak`, `spruce`, `birch`, `jungle`, `acacia`, `dark_oak`, `mangrove`, `cherry`, `bamboo`, `crimson`, `warped`):
  - **10 Beams** (`axis=x|y|z`; bamboo has no beam in upstream `5.0.2`).
  - **11 Palisades** (4-way `north/east/south/west` + `waterlogged`, 1.5-block-tall collision shape, auto-connects to palisades, aligned fence gates, and sturdy non-exception faces).
  - **11 Seats** (`facing`, `attached`, `occupied`, `post`, `waterlogged`; sneak-right-click in air to toggle the post variant, right-click top with an empty hand to sit with no vehicle hearts, sneak to dismount, right-click bottom with any lantern to hang it).
  - **11 Supports** (`facing`, `up`, `horizontal`, `vertical`, `waterlogged`, exact 72-state `MSH2` shapes; sneak-right-click in air to flip upside down, right-click with an axe to toggle big/small on the hit side, sneak-right-click with an axe to hide/unhide a side).
- **Flowing Thatch (`decorative_blocks:thatch`):** Shear a `minecraft:hay_block` to create draping, flowing thatch with untinted golden textures, `0xAC8D08` submerged fog, `0.2x` fall distance, `grass.hit` movement sound, `60/80` flammability, and no bucket pickup or fluid push. Clear source thatch by right-clicking with any hoe, or disable shearing with `/gamerule decorative_blocks:disable_thatch true`.
- **Fire & lighting:**
  - **Brazier & Soul Brazier:** Lit by default (light `15` / `10`), burns entities stepping inside, emits smoke/ember/soul particles and crackle, extinguishes with a shovel, water bucket, or splash water potion, and relights with flint and steel (top face, 1 durability in Survival), fire charge, or burning projectiles.
  - **Bonfire & Soul Bonfire:** Toss `#decorative_blocks:bonfire_activators` (`minecraft:blaze_powder`) into `fire` or `soul_fire` to ignite (light `15` / `14`), with rising smoke, ambient fire sound, burn/ignite damage, and left-click or water extinguish.
  - **Chandelier & Soul Chandelier:** Hanging cutout lights (light `15` / `11`) with flame and smoke particles; also burn for `1600` ticks as furnace fuel.
- **More building blocks:** Bar Panel (iron sound, hand-openable and redstone-driven), Lattice (wood sound, flammable, hand-openable and redstone-driven, `100`-tick fuel), Big Chain (`axis`, `waterlogged`, climbable), Stone Pillar (`waterlogged`), and Rocky Dirt (`minecraft:dirt`, gravel sound).
- **Items & tooltips:** 52 block items in the `Decorative Blocks` creative tab (`decorative_blocks:general`, icon `brazier`), plus `decorative_blocks:blockstate_copy_item` (hidden from the creative tab, matching upstream; sneak-right-click to copy, right-click to paste allowed properties onto the same block without triggering shape updates). Hold Shift over seats, supports, or the copy tool for usage tooltips. Non-nether wood blocks burn for `300` ticks as furnace fuel.
- **Data & assets:** 55 recipes, 54 loot tables, 54 recipe advancements, 41 tags, 53 `26.4.1` item definitions (including `minecraft:block_state` switched 3D icons for seats and supports), `assets/decorative_blocks/icon.png`, and 12 translations.

## License

- Port code: MIT ([`LICENSE`](LICENSE)).
- Upstream assets, data, and design: MIT, Copyright (c) 2021 lilypuree ([`LICENSE-UPSTREAM`](LICENSE-UPSTREAM), [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)).
