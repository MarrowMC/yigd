# You're in Grave Danger (`yigd`) - Unofficial Marrow Port

An **unofficial Marrow port** of [B1n-ry/Youre-in-grave-danger](https://github.com/B1n-ry/Youre-in-grave-danger) (`2.4.18`, MIT) written from scratch in Blood for standalone vanilla Minecraft `26.4.1`.

> Not made by, endorsed by, or affiliated with B1n_ry or Mojang Studios.

![You're in Grave Danger on standalone Marrow 26.4.1](./docs/cover.webp)

## Status

**`v0.0.1` (100% parity, `SHIPPED`).** Requires Marrow `v0.3.8+` (post-`v0.3.7` `main` `94aee11e+`, `SDK_SCHEMA_HASH = 0x64A2ADAA27C2D0CB`).

Verified with `21/21` `marrow test` cases (including a 10,000-step randomized conservation suite and `@budget(max_heap_allocs: 0)` guards) and 5 live headless Minecraft `26.4.1` E2E scenarios (`877/877` checks, `68/68` gameplay assertions) at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`), plus a `493/493` gameplay demo capture with silent OpenAL Soft audio. See [`PARITY.md`](./PARITY.md) for the full feature-by-feature matrix and [`CHANGELOG.md`](./CHANGELOG.md) for release notes.

## Features

- **Grave block (`yigd:grave`):** 4-cardinal `facing`, `waterlogged`, dynamic `STATE_ACTIVE` unbreakability (`0.0f` destroy progress when unclaimed and `!onBreak`, `0.8f` when decorative/claimed/`onBreak`), exact 4-box `MSH2` `VoxelShape` (plus runtime datapack `grave_shape.json` reload), `3,600,000` blast resistance, `PushReaction.IMMOVEABLE`, spawn-protection bypass, End-platform overwrite protection, `#minecraft:wither_immune`, `#minecraft:dragon_immune`, `#c:unbreakable`, `#minecraft:mineable/pickaxe`, shaped crafting recipe, persistent memorial graves, and decorative renamed graves with mountable `player_head` skulls and Silk Touch preservation.
- **In-world 3D rendering:** Front-face 3D player name / epitaph text, upward-facing owner/attached `player_head` on the grave mound, `adaptRenderer` ground-slab mimicry (retextures only the gravel base to match the solid full-cube block underneath while keeping the stone headstone), and a crisp through-wall glowing 4-box outline gated by `glowingDistance`, server-synced caps, and `yigd:death_sight`.
- **Death capture and safe placement:** Atomically suppresses vanilla item and XP drops on natural, `/kill`, `/damage`, and `CMD_APPLY_DAMAGE` deaths (including carried cursor stacks in open chests) while preserving death-screen `Score:`. Captures all 41 slots with full `MCP1` components, real localized death messages and `DamageSource.getMsgId()`, and exact 64-bit integer XP (with `spawn_xp_orb` when `storeXp = false`, `ON_GROUND`, timeout, or disallowed). Respects `keep_inventory`, spectators, `Curse of Vanishing`, `PREVENT_EQUIPMENT_DROP`, `PREVENT_ARMOR_CHANGE`, `yigd:soulbound` (plus `#yigd:soulbound` / `#yigd:vanishing` / `#yigd:death_sight` enchantment tags), `Botania_keepIvy`, slot overrides, `grave_areas.json`, `graveyard.json`, `itemLoss`, and `world_border` clamping.
- **Claiming and anti-dupe safety:** Atomic `UNCLAIMED -> CLAIMED` transition, `onClick` / `onBreak` / `onSneak` / `onStand` retrieval, `GRAVE` vs `INVENTORY` layout priority, optional stack merging, `Curse of Binding` protection, `graveRobbing` timer + `killerSkipWaitTime` + offline robbery alerts, `graveTimeout`, `randomSpawn` (SNBT entity spawn on claim), `extraItemDrops` (with SNBT), and BLAKE3-256-checksummed `.msav` backups.
- **Items, tooltips, and enchantments:** `yigd:death_scroll` (bind/rebind, `onCraftedBy` auto-bind, runtime `useTime` bow-draw, vanilla `ItemCooldowns` HUD sweep, `isEnabled`, view/restore/teleport), `yigd:grave_key` (`ANY_GRAVE`, `PLAYER_GRAVE`, `SPECIFIC_GRAVE`, `onCraftedBy`, `isEnabled`), Grave Compass (`minecraft:compass` with `minecraft:lodestone_tracker`, `tracked: false`), dynamic `HOOK_ITEM_TOOLTIP` binding lines, `yigd:soulbound`, and `yigd:death_sight`.
- **Native Minecraft GUIs and Mod Menu:** `GraveOverviewScreen` (with real vanilla item tooltips), `GraveSelectionScreen`, `PlayerSelectionScreen`, and a 6-tab `ConfigScreen` built on `kit_vanilla` (`0px` radius, stepped 9-slice stone bevels, recessed inset wells, chunky scrollbars, JEI exclusions, two-step `Escape`, `Backspace` navigation, zero ghost screens), plus `MCAT` metadata and `has_config_screen: true` (`SCREEN_EVENT_OPEN_CONFIG`).
- **Brigadier commands:** Declarative `/yigd` command tree with tab completion, `/execute as` support, and strict non-op permission gating: `/yigd`, `latest`, `grave [player]`, `list [player]`, `moderate`, `restore [player [x y z]]`, `rob <player|uuid>`, `whitelist [add|remove|toggle|list]`, `delete <uuid>`, `lock|unlock <uuid>`, `reload`, and `config`.
- **Cross-mod `accessories` support:** Calls `accessories.api.v1` (`ExtractDeathDrops` / `RestoreSlots`) via `Core.service_call` when `MarrowMC/accessories` is installed, degrading gracefully when absent and folding any overflow into the player's inventory without voiding.
- **Translations:** All 6 upstream locales (`en_us`, `de_de`, `es_mx`, `fr_fr`, `ko_kr`, `zh_tw`).

## License and Attribution

MIT License. See [`LICENSE`](./LICENSE), [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) (including the full list of excluded Mojang-derived upstream textures and clean-room replacements).
