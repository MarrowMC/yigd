# You're in Grave Danger (`yigd`) - Unofficial Marrow Port

An **unofficial Marrow port** of [B1n-ry/Youre-in-grave-danger](https://github.com/B1n-ry/Youre-in-grave-danger) (`2.4.18`, MIT) written from scratch in Blood for standalone vanilla Minecraft `26.4.1`.

> Not made by, endorsed by, or affiliated with B1n_ry or Mojang Studios.

![You're in Grave Danger on standalone Marrow 26.4.1](./docs/cover.webp)

## Status

**In progress (`BLOCKED_ON_CORE`, not yet tagged `v0.0.1`).**

The core death, grave, respawn, 3D rendering, GUI, command, networking, and persistence pipeline is built, unit-tested (16/16 `marrow test` including a 10,000-step randomized conservation suite and `@budget(max_heap_allocs: 0)` checks), and verified live on headless Minecraft `26.4.1` at both `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`). A handful of remaining Marrow core primitives are tracked in [`PARITY.md`](./PARITY.md) before cutting `v0.0.1`.

## Features

- **Grave block (`yigd:grave`):** 4-cardinal `facing`, `waterlogged` (`SimpleWaterloggedBlock`), exact 4-box `MSH2` `VoxelShape`, `3,600,000` blast resistance, `PushReaction.IMMOVEABLE`, `#minecraft:wither_immune`, `#minecraft:dragon_immune`, `#c:unbreakable`, `#minecraft:mineable/pickaxe`, shaped crafting recipe, unclaimed break protection, persistent memorial graves, and decorative renamed graves with mountable `player_head` skulls and Silk Touch preservation.
- **In-world 3D rendering:** Front-face 3D player name / epitaph text (`Gpu.world_text_draw`), upward-facing owner/attached `player_head` on the gravel mound (`Gpu.world_item_draw` with `minecraft:profile`), and through-wall glowing 4-box outline (`Gpu.line_draw` with `BEAM_NO_DEPTH`) gated by `glowingDistance`, server-synced caps, and `yigd:death_sight`.
- **Death capture and safe placement:** Captures all 41 player slots (hotbar, main, armor, offhand) with full `MCP1` component persistence (enchantments, custom names, durability, shulker boxes, bundles, potions, mod components) plus exact-integer XP split. Respects `keep_inventory`, spectators, `Curse of Vanishing`, `yigd:soulbound` (including `loseSoulboundLevelOnDeath`), `Botania_keepIvy`, slot overrides, item tags, `grave_areas.json`, and `itemLoss`. Clamps void deaths with per-dimension `blockUnderGrave`, handles lava (never restores lava on claim) and water (waterlogged), protects End exit portal bedrock, and never overwrites bedrock, portals, indestructible blocks, block entities, or existing graves.
- **Claiming and anti-dupe safety:** Atomic `UNCLAIMED -> CLAIMED` transition, `onClick` / `onBreak` / `onSneak` / `onStand` retrieval, `GRAVE` vs `INVENTORY` layout priority, optional stack merging, `Curse of Binding` protection (never strips worn binding armor, never forces grave binding armor back on), `graveRobbing` timer + `killerSkipWaitTime` + offline robbery alerts, `graveTimeout`, and BLAKE3-256-checksummed `.msav` backups.
- **Items and enchantments:** `yigd:death_scroll` (bind/rebind, view, restore, teleport, cooldown, consume), `yigd:grave_key` (`ANY_GRAVE`, `PLAYER_GRAVE`, `SPECIFIC_GRAVE`), Grave Compass (`minecraft:compass` with `minecraft:lodestone_tracker`, `tracked: false`, `consumeOnUse`, `deleteWhenUnlinked`, `pointToClosest`), `yigd:soulbound`, and `yigd:death_sight`.
- **Native Minecraft GUIs:** `GraveOverviewScreen`, `GraveSelectionScreen`, `PlayerSelectionScreen`, and a 6-tab `ConfigScreen` built on `kit_vanilla` (`0px` radius, stepped 9-slice stone bevels, recessed inset list wells, chunky scrollbars, JEI exclusions, two-step `Escape`, `Backspace` navigation, zero ghost screens).
- **Commands:** `/yigd`, `/yigd latest`, `/yigd grave [player]`, `/yigd moderate`, `/yigd restore [player [x y z]]`, `/yigd rob <player|uuid>`, `/yigd whitelist [add|remove|toggle|list]`, `/yigd delete <uuid>`, `/yigd lock|unlock <uuid>`, `/yigd reload`, and `/yigd config`, all strictly enforcing `perm_level` and ownership.
- **Security hardening:** Server-authoritative, rate-limited, fail-closed `NetC2s` handlers enforce ownership on `Lock`, `RequestOverview`, `RequestSelection`, `RequestKey`, and `RequestCompass` (plus server-side `recovery_compass` verification).
- **Cross-mod `accessories` codec:** Includes the byte-exact `accessories.api.v1` IPC codec (`ExtractDeathDrops` / `RestoreSlots`) for `MarrowMC/accessories`, ready for `Core.service_call`.
- **Translations:** All 6 upstream locales (`en_us`, `de_de`, `es_mx`, `fr_fr`, `ko_kr`, `zh_tw`).

## License and Attribution

MIT License. See [`LICENSE`](./LICENSE), [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) (including the full list of excluded Mojang-derived upstream textures and clean-room replacements).