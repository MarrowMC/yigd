# Changelog

## 2026-12-26 v0.0.2

Compatibility and packaging update for Marrow `v0.3.9` on Minecraft `26.4.1`.

### Highlights

- **Automatic common tags:** Declares `include_c_tags: true` in `marrow.blood` so Marrow automatically bundles its 320 seeded `c:*` tags without requiring `--include-c-tags` at fuse time, while keeping `yigd:grave` in `#c:unbreakable`.
- **Marrow `v0.3.9` readiness and fuzz verification:** Bumps the minimum SDK requirement to `^0.3.8` and verifies item conservation and fault-injection safety with `marrow fuzz`.

### Packaging and Compatibility

#### Improvements

- Added `include_c_tags: true` to `marrow.blood` and kept `data/c/tags/block/unbreakable.json` (`replace: false`) so `yigd:grave` stays registered under `#c:unbreakable`.
- Updated `sdk` from `^0.3.7` to `^0.3.8` for Marrow `v0.3.8` / `v0.3.9` compatibility.
- Confirmed `MCAT` metadata, `icon`, and `SCREEN_EVENT_OPEN_CONFIG` remain intact, and verified zero raw `MeshInstance.light_mat` usage.

## 2026-12-25 v0.0.1

Initial unofficial Marrow port of You're in Grave Danger `2.4.18` (`B1n-ry/Youre-in-grave-danger@91d2bd9e`, MIT) for standalone vanilla Minecraft `26.4.1`. Requires Marrow `v0.3.8+` (post-`v0.3.7` `main` `94aee11e+`, `SDK_SCHEMA_HASH = 0x64A2ADAA27C2D0CB`).

### Highlights

- **Zero-dupe gravestones on every death path:** Captures all 41 inventory slots, carried cursor stacks from open containers, and exact 64-bit integer XP with zero stray drops across natural, `/kill`, `/damage`, lava, and void deaths.
- **Authentic 3D gravestones and adaptable slabs:** Renders front-face 3D epitaph text, upward-facing player skulls, through-wall glowing outlines, and optional `adaptRenderer` ground slabs that match the block beneath each grave.
- **Full recovery items, GUIs, and Brigadier `/yigd`:** Ships `Death Scroll`, `Grave Key`, `Grave Compass`, `Soulbound`, `Death Sight`, dynamic item tooltips, 4 native `kit_vanilla` screens with Mod Menu integration, and tab-completed `/yigd` commands.

### Gameplay and World Protection

#### Improvements

- Added `yigd:grave` with 4-cardinal facing, waterlogging, exact 4-box `MSH2` shapes, `3,600,000` blast resistance, `PushReaction.IMMOVEABLE`, dynamic unbreakability while unclaimed (`BLK_UNBREAKABLE_WHEN_ACTIVE`), spawn-protection bypass, and End-platform protection.
- Added safe grave placement across void (with per-dimension `blockUnderGrave`), lava, water, End exit portal, and `WorldBorder` clamping without ever overwriting bedrock, portals, block entities, or existing graves.
- Added real localized death messages and `DamageSource.getMsgId()` matching for `ignoredDeathTypes`, plus in-world XP orb spawning (`storeXp = false`, `ON_GROUND`, timeout, and disallowed deaths).
- Added `onClick`, `onBreak`, `onSneak`, and `onStand` retrieval, `GRAVE` vs `INVENTORY` merge priority, `Curse of Binding` / `PREVENT_ARMOR_CHANGE` and `PREVENT_EQUIPMENT_DROP` handling, `graveRobbing` with offline alerts, `graveTimeout`, `randomSpawn` SNBT entities, and `extraItemDrops` SNBT gifts.
- Added stacked datapack `/reload` support for `data/yigd/custom/{graveyard,grave_areas,grave_shape}.json`, including runtime `VoxelShape` overrides.
- Added `accessories.api.v1` inter-mod death extraction and slot restoration via `Core.service_call`, with graceful fallback when `accessories` is not loaded.
- Added BLAKE3-256-checksummed `.msav` persistence for graves, pending respawns, decorative graves, and `MCP1` item components.

### Items, Rendering, and UI

#### Improvements

- Added `yigd:death_scroll` (runtime `useTime` bow-draw, vanilla `ItemCooldowns` HUD sweep, `onCraftedBy` auto-bind, `isEnabled`), `yigd:grave_key` (`ANY_GRAVE`, `PLAYER_GRAVE`, `SPECIFIC_GRAVE`), and `Grave Compass` (`minecraft:lodestone_tracker`).
- Added dynamic `HOOK_ITEM_TOOLTIP` binding tooltips for `Death Scroll`, `Grave Key`, `Grave Compass`, and silk-touched `yigd:grave` items, plus real vanilla item tooltips inside `GraveOverviewScreen`.
- Added `adaptRenderer` via `Gpu.set_block_materials` to retexture only the grave's gravel ground slab to match the solid full-cube block underneath.
- Added `GraveOverviewScreen`, `GraveSelectionScreen`, `PlayerSelectionScreen`, and a 6-tab `ConfigScreen` (including Mod Menu `MCAT` metadata and `SCREEN_EVENT_OPEN_CONFIG`), plus all 6 upstream translations (`en_us`, `de_de`, `es_mx`, `fr_fr`, `ko_kr`, `zh_tw`).
- Added declarative Brigadier `/yigd` registration with tab completion, `/execute as` support, and non-op permission gating.

### Security and Correctness

#### Bug fixes

- Fixed upstream `ServerPacketHandler` ownership checks on `LockGraveC2S`, `GraveOverviewRequestC2S`, `RequestKeyC2S`, and `RequestCompassC2S` (including server-side `recovery_compass` verification), with rate-limited, fail-closed decoding.
- Fixed upstream bugs in whitelist/blacklist enforcement, `robPriority` lookup, `sellOutOfflinePeople`, `addBackup` eviction order, compass consumption timing, `Death Sight` `OWN_GRAVES`, `itemLoss` shrink-before-copy ordering, `dropPercentage + keepPercentage > 100` XP capping, `viewLatest` ordering, `PlayerSelectionScreen` initial filter, and `GraveOverrideAreas.y_dependent`.
- Sanitized substituted player names in `randomSpawn.spawnNbt` and replaced 8 Mojang-derived or non-pixel-grid upstream PNGs with vanilla texture references and clean-room MIT 16x16 art.
