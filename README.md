# Decorative Blocks (Unofficial Marrow Port)

An **unofficial Marrow port** of [Decorative Blocks](https://github.com/lilypuree/Decorative-Blocks) `5.0.2` (by Lilypuree and Stohun, MIT) written in clean-room Blood for standalone vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with the upstream authors.

![Decorative Blocks showcase](docs/cover.webp)

## Status

**In progress (`BLOCKED_ON_CORE`, unreleased).** The working slice builds, passes unit and `SimHost` tests (`10/10`), and passes live headless Minecraft `26.4.1` E2E checks (`321/321` at `1280x720`, `132/132` at `3440x1440`, strict input and strict logs, zero traps). No `v0.0.1` tag is cut yet because 6 Marrow core primitives (`DB-GAP-01` through `DB-GAP-06`) are still pending for 100% upstream parity. See [`PARITY.md`](PARITY.md) for the exact row-by-row status.

## Included Content

- **Namespace:** `decorative_blocks` (mod ID / Blood package: `decorativeblocks`)
- **11 wood sets** (`oak`, `spruce`, `birch`, `jungle`, `acacia`, `dark_oak`, `mangrove`, `cherry`, `bamboo`, `crimson`, `warped`):
  - 10 Beams (`axis=x|y|z`; bamboo has no beam in upstream `5.0.2`)
  - 11 Palisades (4-way `north/east/south/west` + `waterlogged`, 1.5-block-tall collision shape, auto-connects to palisades, aligned fence gates, and sturdy non-exception faces)
  - 11 Seats (`facing`, `attached`, `occupied`, `post`, `waterlogged`; right-click top with empty hand to sit, sneak to dismount, right-click bottom with any lantern to hang it)
  - 11 Supports (`facing`, `up`, `horizontal`, `vertical`, `waterlogged`, exact 72-state `MSH2` shapes)
- **Standalone blocks:** Brazier and Soul Brazier (`lit`, `waterlogged`, shovel extinguish, flint and steel / fire charge relight, waterlog extinguish), Chandelier and Soul Chandelier, Bonfire and Soul Bonfire, Bar Panel (hand-openable and redstone-driven), Lattice (hand-openable and redstone-driven), Big Chain (`axis`, `waterlogged`, climbable), Stone Pillar (`waterlogged`), Rocky Dirt.
- **Items:** 52 block items in the `Decorative Blocks` creative tab (`decorative_blocks:general`, icon `brazier`), plus `decorative_blocks:blockstate_copy_item` (hidden from the creative tab, matching upstream; sneak-right-click to copy, right-click to paste allowed properties onto the same block).
- **Data & assets:** 55 recipes, 54 loot tables, 54 recipe advancements, 41 tags, 53 `26.4.1` item definitions (including `minecraft:block_state` switched icons for seats and supports), and 12 translations.
- **Pending core support:** `decorative_blocks:thatch` flowing fluid/block, non-living `noPhysics` seat entity base, `MarrowBlockItem.use` (in-air sneak-switch) + sneak-axe dispatch + exact sub-block hit coordinates, `ItemEntity.hurtServer` bonfire activation, `BlockSoundSet` / flammability / `PushReaction` / `entityInside` / projectile hits / synchronous neighbor updates, ambient particles, `CookingFuel`, Shift hover tooltips, custom `GameRule`, tool wear, and `UPDATE_KNOWN_SHAPE` `set_block` flags.

## License

- Port code: MIT ([`LICENSE`](LICENSE)).
- Upstream assets, data, and design: MIT, Copyright (c) 2021 lilypuree ([`LICENSE-UPSTREAM`](LICENSE-UPSTREAM), [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)).
