# Parity Manifest: `yigd` (You're in Grave Danger)

- **Upstream:** `https://github.com/B1n-ry/Youre-in-grave-danger`
- **Pinned branch / tag:** `1.21-fabric` (`1.21.1-2.4.18-fabric`)
- **Pinned commit SHA:** `91d2bd9efb11e52a3a8177c21fe39f2e43591322`
- **License:** MIT (`LICENSE` blob `dc7436d0d8712dc07d279265a409b8f168a98138`, zero nested non-permissive licenses; 8 Mojang-derived/non-pixel-grid PNGs excluded and replaced in `THIRD_PARTY_NOTICES.md`)
- **Marrow mod ID / package / namespace:** `yigd` / `yigd` / `yigd`
- **Target Minecraft:** `26.4.1` (standalone vanilla, JDK 25 FFM)
- **Verified Marrow snapshot:** `snap-94aee11e` (`marrow 0.3.7` + post-`v0.3.7` through `#628`, `SDK_SCHEMA_HASH = 0x64A2ADAA27C2D0CB`, `ABI_SCHEMA_HASH = 0x85489C13272F9C82`)
- **Overall status:** `SHIPPED` (`v0.0.1`, 100% parity: `62` `done`, `0` `todo`, `0` `blocked`; all 13 `GAP-YIGD-01..13` resolved)

## Upstream Surface Counts

| Surface | Upstream count | Ported | Remaining | Notes |
| --- | --- | --- | --- | --- |
| Blocks | 1 (`yigd:grave`) | 1 | 0 | `STATE_FACING \| STATE_WATERLOGGED \| STATE_ACTIVE`, `BLK_UNBREAKABLE_WHEN_ACTIVE`, `BLK_BYPASS_SPAWN_PROTECTION`, `BLK_PROTECT_FROM_END_PLATFORM` |
| Items | 3 (`grave`, `death_scroll`, `grave_key`) + Grave Compass (`minecraft:compass`) | 4 | 0 | Runtime `useDuration` (`USE_ANIM_BOW`), `ItemCooldowns` HUD sweep, `onCraftedBy` auto-bind, `isEnabled`, dynamic `HOOK_ITEM_TOOLTIP` |
| Enchantments | 2 (`yigd:soulbound`, `yigd:death_sight`) | 2 | 0 | `Registries.ENCHANTMENT` tags in `MTAG` + `PREVENT_ARMOR_CHANGE` / `PREVENT_EQUIPMENT_DROP` |
| Creative tabs | 1 vanilla (`minecraft:functional_blocks`) | 1 | 0 | Linked via `add_item_in_tab` |
| Recipes | 1 shaped (`yigd:grave`) | 1 | 0 | Migrated to `data/yigd/recipe/grave.json` (`26.4.1`) |
| Loot tables | 1 (`blocks/grave`) | 1 | 0 | Silk Touch metadata copy handled in `on_block_break` |
| Tags | 16 (`yigd` + `minecraft` + `c`) | 16 | 0 | All verified live (`max_unloaded_server_data: 0`) |
| Custom data JSON | 3 (`graveyard`, `grave_areas`, `grave_shape`) | 3 | 0 | Stacked `ResourceManager` load + `/reload` via `Data.data_revision` + `block_set_shape_override` |
| GUIs | 4 (`Overview`, `Selection`, `Players`, `Config`) | 4 | 0 | Native `kit_vanilla` classic stone + `MCAT` `has_config_screen: true` (`SCREEN_EVENT_OPEN_CONFIG`) |
| Commands | 1 root (`/yigd`, 7 upstream + 4 additive subs) | 11 | 0 | Declarative Brigadier `MCMD` v1 tree in `marrow.blood` + `/execute as` + non-op gating |
| Packets | 9 C2S (+1 additive `Teleport`), 4 S2C (+3 render sync) | 17 | 0 | Hardened ownership + rate limiting |
| Sounds | 0 custom `.ogg` (vanilla `SoundEvents` only) | 7 triggers | 0 | Verified silently with `--audio-wav` (`ALSOFT_DRIVERS=wave`) |
| Keybinds | 0 | 0 | 0 | `Escape` (two-step) and `Backspace` (back) in screens |
| Locales | 6 (`en_us`, `de_de`, `es_mx`, `fr_fr`, `ko_kr`, `zh_tw`) | 6 | 0 | 1,559 compiled `MLOC2` entries, 0 em dashes |

## Detailed Parity Rows

### 1. Blocks & World Protection

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `BLK-01` | `yigd:grave` block + `facing` (N/E/S/W) + `waterlogged` (`SimpleWaterloggedBlock`) | `done` | `STATE_FACING \| STATE_WATERLOGGED \| STATE_ACTIVE`, `BLK_WATERLOGGABLE`, verified live |
| `BLK-02` | Exact 4-box `VoxelShape` (outline, collision, raycast) rotated for 4 facings | `done` | `MSH2` keys `2..5` (`active=false`), `10..13` (`active=true`), and `DEFAULT` (`0xFFFF`) |
| `BLK-03` | Blast resistance `3,600,000`, `PushReaction.IMMOVEABLE`, `noOcclusion`, `BlockSound.Stone`, non-flammable | `done` | Non-tickless `BlockDef`, `RENDER_CUTOUT` |
| `BLK-04` | `#minecraft:wither_immune`, `#minecraft:dragon_immune`, `#c:unbreakable`, `#minecraft:mineable/pickaxe` | `done` | Verified `max_unloaded_server_data: 0` |
| `BLK-05` | Unclaimed grave break protection + `onBreak` claim + persistent/decorative mining | `done` | Server-side `on_block_break` veto (`Core.cancel_event()`) |
| `BLK-06` | Dynamic `getDestroyProgress` (`0.0f` when unclaimed & `!onBreak`, `0.8f` otherwise) | `done` | `BLK_UNBREAKABLE_WHEN_ACTIVE` + `STATE_ACTIVE` (`#628`); flips to `false` on persistent claim or `onBreak=true` |
| `BLK-07` | Decorative grave custom name (from renamed item) + mountable `player_head` + Silk Touch drop | `done` | `on_block_place`, `on_block_interact`, `on_block_break` + `MCP1` (`active=false`) |
| `BLK-08` | Relocating a silk-touched grave updates `(dim, pos)` without resurrecting `CLAIMED` | `done` | Anti-dupe: only `DESTROYED` returns to `UNCLAIMED` (restoring `active=!onBreak`) |
| `BLK-09` | Persistent memorial graves (epitaph + in-game day + UTC date/time + AM/PM) | `done` | Uses `Core.wall_time_ns()` (UTC; no host local TZ offset) |
| `BLK-10` | External destruction detection (`/setblock`, etc.) -> `DESTROYED`, notify owner, optional drop | `done` | Checked every 20 ticks on loaded chunks after 10-tick grace |
| `BLK-11` | `DedicatedServer.isUnderSpawnProtection` bypass (`overrideSpawnProtection`) | `done` | `BLK_BYPASS_SPAWN_PROTECTION` (`#628`; static `BlockDef` flag matching upstream default `true`) |
| `BLK-12` | `EndPlatformFeature.createEndPlatform` does not overwrite `yigd:grave` | `done` | `BLK_PROTECT_FROM_END_PLATFORM` (`#628`) |

### 2. Death Capture, Drop Rules, XP & Safe Placement

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `DTH-01` | Capture all 41 slots (hotbar, main, armor, offhand) + open-container cursor stack with full `MCP1` | `done` | Promoted to persistent Blood-range `meta_id`; verified live with 12 diamonds on cursor in an open chest (`#612`) |
| `DTH-02` | Respect `keep_inventory` gamerule and Spectator mode (no grave, no dupe) | `done` | Verified live (`CHECK_KEEPINV_OK`, `CHECK_KEEPINV_NOGRAVE_OK`) |
| `DTH-03` | Atomic suppression of vanilla death item & XP drops (natural deaths) | `done` | Verified live on 36-block fall (`CHECK_ZERO_ITEM_DROPS_OK`, `CHECK_ZERO_XP_DROPS_OK`) |
| `DTH-04` | Atomic suppression on re-entrant `drainServerCommands` deaths (`/kill`, `/damage`, `CMD_APPLY_DAMAGE`) + preserve death-screen `score` | `done` | `Core.suppress_vanilla_drops()` honored via `OUT_SUPPRESS_VANILLA_DROPS` + `drainDeathCommandsForActor` (`#612`); verified live |
| `DTH-05` | Exact localized `DamageSource.getLocalizedDeathMessage` & `msgId` | `done` | `WorldRead.death_event_text` (`#628`); verified live (`MarrowE2E was slain by Grim using [Doomblade]`, `hit the ground too hard`) |
| `DTH-06` | Drop rule precedence (slot lists, item tags, `Botania_keepIvy`, `grave_areas`, vanishing, soulbound) | `done` | Enchanted books with `STORED_ENCHANTMENTS` stay safe |
| `DTH-07` | `loseSoulboundLevelOnDeath` (decrement or remove `yigd:soulbound` in `MCP1`) | `done` | Preserves sibling enchantments; unit-tested |
| `DTH-08` | `dropPlayerHead` (`minecraft:player_head` with `minecraft:profile`) | `done` | Canonical sorted named-root NBT |
| `DTH-09` | `itemLoss` (percent/count, stack/single, weighted/uniform, `lossDropRule`, `canLoseSoulbound`, `loss_immune`) | `done` | Applied before splitting soulbound/drop; fixes upstream shrink-before-copy bug |
| `DTH-10` | XP split (`PERCENTAGE`, `VANILLA`, `BEST_OF_BOTH`, `WORST_OF_BOTH`, `dropPercentage`, `keepPercentage`) | `done` | Exact `i64` math; caps `stored + kept <= original` (anti-dupe) |
| `DTH-11` | In-world XP orb spawning (`ExpComponent.dropAll`) & exact integer `CMD_PLAYER_XP` | `done` | `WorldWrite.spawn_xp_orb` (`#501`) + exact 64-bit XP (`#530`); verified live (`550` XP -> Lv `20`, `CHECK_SPAWN_XP_ORB_OK`) |
| `DTH-12` | Safe placement: void clamp + `blockUnderGrave`, top-Y, lava/water, End portal, `tryGenerateOnGround`, `generateOnLastGroundPos`, 3-pass Manhattan, never overwrites bedrock/portals/BE/grave | `done` | Verified live (normal, lava, void `y=-60` + cobble `y=-61`, waterlogged) |
| `DTH-13` | `generateOnlyWithinBorder` clamping to `Level.getWorldBorder()` | `done` | `WorldRead.world_border` (`#628`), clamps origin & filters Manhattan candidates; verified live (`8,64,0` -> `4,64,0`) |
| `DTH-14` | `requireItem` / `requiredItemCount`, `dimensionBlacklist`, `ignoredDeathTypes`, `generateEmptyGraves`, whitelist/blacklist | `done` | Matches live `DamageSource.getMsgId()` and damage-type IDs; fixes upstream missing `return false` |
| `DTH-15` | `maxBackupsPerPerson` + `dropFromOldestWhenDeleted` + BLAKE3-256 `.msav` persistence | `done` | Fixes upstream `delete()` status flip before checking `UNCLAIMED` |
| `DTH-16` | Respawn: soulbound restore, `treatBindingCurse`, kept XP, vitals, effects, `extraItemDrops` (with SNBT), `informGraveLocation`, respawn gifts | `done` | `WorldWrite.component_intern_snbt` (`#628`); verified live (`CHECK_EXTRA_DROP_SNBT_OK`) |

### 3. Claiming, Robbing, Timeout & Random Spawn

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `CLM-01` | Retrieval modes: `onClick`, `onBreak`, `onSneak`, `onStand` | `done` | `onSneak`/`onStand` evaluated at 20 Hz on `on_server_tick` |
| `CLM-02` | Atomic `UNCLAIMED -> CLAIMED` (no double-claim), `dropOnRetrieve` (`IN_INVENTORY` / `ON_GROUND`), `dropGraveBlock` | `done` | Status flipped before granting items/XP; `xp_claimed` prevents XP dupe on restore |
| `CLM-03` | `GRAVE` vs `INVENTORY` priority, `mergeStacksOnRetrieve`, exact slot restore, overflow drop | `done` | Verified by 10,000-step fuzz + live `CHECK_MERGE_50_OK`; fixes upstream `ROB_PRIORITIES` typo |
| `CLM-04` | `Curse of Binding` handling (pull grave binding armor; keep worn binding armor locked) | `done` | Verified in 10,000-step fuzz and live (`CHECK_BINDING_PULLED_OK`) |
| `CLM-05` | `replaceOldWhenClaimed` respecting `#yigd:replace_grave_blacklist` (lava/fire/cactus) | `done` | Verified live (`CHECK_LAVA_SAFE_OK`) |
| `CLM-06` | `requireShovelToLoot` (`#minecraft:shovels`) | `done` | Actionbar notice on deny |
| `CLM-07` | `graveRobbing` (enabled, timer + `TimeUnit`, `killerSkipWaitTime`, `notifyWhenRobbed`, `tellWhoRobbed`, offline queue) | `done` | Queued in `.msav`, delivered on `on_player_join` |
| `CLM-08` | `graveTimeout` (timer + `TimeUnit`, `dropContentsOnTimeout`) | `done` | Drops items and spawns XP orbs via `WorldWrite.spawn_xp_orb` |
| `CLM-09` | `sellOutOfflinePeople` on disconnect | `done` | Fixes upstream list-mutation bug |
| `CLM-10` | `randomSpawn` (spawn configured vanilla/mod entity with SNBT template on claim) | `done` | `WorldWrite.spawn_entity_nbt` (`#628`) with quote/backslash sanitization; verified live (zombie wearing `player_head`) |

### 4. Items, Enchantments & Data

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `ITM-01` | `yigd:death_scroll` (bind/rebind, `VIEW_CONTENTS`, `RESTORE_CONTENTS`, `TELEPORT_TO_LOCATION`, `consumeOnUse`, respawn gift) | `done` | Ownership/perm checked on view & teleport; verified live |
| `ITM-02` | `yigd:death_scroll` runtime `useTime` bow-draw, vanilla `ItemCooldowns` HUD sweep, `onCraftedBy`, `Item.isEnabled` | `done` | `USE_ANIM_BOW`, `item_set_runtime_props`, `player_set_item_cooldown`, `EV_FLAG_ITEM_CRAFTED` + `item_crafted_set_meta` (`#628`) |
| `ITM-03` | `yigd:grave_key` (`ANY_GRAVE`, `PLAYER_GRAVE`, `SPECIFIC_GRAVE`, `required`, `rebindable`, `receiveOnRespawn`, `obtainableFromGui`, `onCraftedBy`, `isEnabled`) | `done` | Consumed only after claim passes; verified live |
| `ITM-04` | Grave Compass (`minecraft:compass` + `lodestone_tracker` `tracked:false`, `consumeOnUse`, `deleteWhenUnlinked`, `cloneRecoveryCompassWithGUI`, `pointToClosest`) | `done` | Fixes upstream `linked_grave` key mismatch & pre-auth consume |
| `ITM-05` | `yigd:soulbound` & `yigd:death_sight` `26.4.1` data-driven enchantments | `done` | Verified live (`CHECK_SOULBOUND_ENCH_LOADED_OK`) |
| `ITM-06` | Third-party `#yigd:soulbound` / `#yigd:vanishing` / `#yigd:death_sight` tag queries + `PREVENT_ARMOR_CHANGE` / `PREVENT_EQUIPMENT_DROP` | `done` | `Registries.ENCHANTMENT` in `MTAG` + `ITEM_FLAG_PREVENT_*` (`#591`); `enableSoulbound`/`deathSight.enabled` gate gameplay effect (see note below) |
| `ITM-07` | Dynamic item tooltips (`death_scroll`, `grave_key`, Grave Compass, silk-touched `grave`) | `done` | `HOOK_ITEM_TOOLTIP` (`#532`); verified live (`18`, `19`, `20` screenshots) |
| `DAT-01` | `data/yigd/custom/{graveyard,grave_areas,grave_shape}.json` external datapack `/reload` & runtime `VoxelShape` reload | `done` | `Data.data_revision` + `list_data_resources` + `read_data_resource` (`#591`) + `block_set_shape_override` (`#628`) |
| `DAT-02` | `26.4.1` `assets/yigd/items/*.json`, `recipe/grave.json`, `loot_table/blocks/grave.json`, all 16 tags | `done` | Verified live (`CHECK_RECIPE_OK`, `0` unloaded server data) |

### 5. Rendering, GUIs, Commands, Networking & Compat

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `RND-01` | 3D front-face gravestone text (`useTextRenderer`) | `done` | `Gpu.world_text_draw`, verified live at 720p & 1440p |
| `RND-02` | 3D upward-facing owner/attached `player_head` (`useSkullRenderer`) | `done` | `Gpu.world_item_draw` + `Ui.component_intern_client`, verified live |
| `RND-03` | Glowing through-wall outline (`useGlowingEffect`, `glowingDistance`, `death_sight`, server-synced caps) | `done` | `Gpu.line_draw` (`BEAM_PIXEL_WIDTH \| BEAM_NO_DEPTH`) 4-box outline; `OutlineBufferSource` was removed in `26.4.1` Renderpearl |
| `RND-04` | `adaptRenderer` (mimic solid full-cube block beneath grave's ground slab) | `done` | `Gpu.set_block_materials` (`MAT_MATCH_SPRITE` on `minecraft:block/gravel`, `#544`); verified live on `netherrack` and `oak_planks` |
| `GUI-01` | `GraveOverviewScreen` (armor/offhand/main/hotbar/extra, info, XP orb + outlined level, 4 filters, perm-gated actions, real vanilla `item_tooltip_lines`, Back) | `done` | Verified live at 720p & 1440p |
| `GUI-02` | `GraveSelectionScreen` (newest first, search, 4 filter toggles, status tint, scrollbar, tooltips, Config/Back) | `done` | Verified live at 720p & 1440p |
| `GUI-03` | `PlayerSelectionScreen` (search, 4-mode filter button, player head, counts, tooltips) | `done` | Fixes upstream initial-filter bug; verified live |
| `GUI-04` | `ConfigScreen` (6 fused stone tabs, scrollable well, toggles/steppers/cycles incl. scroll charge/cooldown, Reset/Cancel/Save, syncs priorities) | `done` | Verified live; persists `config/yigd.bcfg` |
| `GUI-05` | Two-step `Escape`, `Backspace` back, JEI exclusion rects, `DISABLE_TWEAKS`, zero ghost screens | `done` | Verified across full JVM reload |
| `GUI-06` | Mod Menu metadata (`MCAT`) and `OPEN_CONFIG` config-screen button | `done` | `has_config_screen: true` + `on_screen_lifecycle` (`SCREEN_EVENT_OPEN_CONFIG`, `#608`) |
| `CMD-01` | All `/yigd` subcommands + `mainCommand` + strict `perm_level` checks | `done` | Verified in `SimHost` & live |
| `CMD-02` | Brigadier command-tree registration, tab completion, `/execute as`, non-op hiding/denial | `done` | Declarative `commands: [...]` (`MCMD` v1, `#614`); verified live in `04_full_parity` and `05_nonop` |
| `NET-01` | All 9 upstream C2S (+ `Teleport`) & 4 upstream S2C (+ 3 render sync), fail-closed, rate-limited, ownership-checked | `done` | Fixes upstream IDORs in `Lock`, `Overview`, `RequestKey`, `RequestCompass` |
| `CMP-01` | `MarrowMC/accessories` inter-mod death extract & restore (`accessories.api.v1`) | `done` | `Core.service_exists` + `Core.service_call` (`#591`); graceful no-op when absent, fail-safe overflow fold on restore |
| `LOC-01` | All 6 upstream translations (`en_us`, `de_de`, `es_mx`, `fr_fr`, `ko_kr`, `zh_tw`) | `done` | 0 em dashes, 1,559 `MLOC2` entries |

## Minecraft `26.4.1` / Marrow Platform Notes

- **Through-wall outline (`RND-03`):** Mojang removed `net.minecraft.client.renderer.OutlineBufferSource` in `26.4.1` Renderpearl. `yigd` renders a crisp 4-box through-wall silhouette via `Gpu.line_draw` (`BEAM_PIXEL_WIDTH | BEAM_NO_DEPTH`).
- **Config-gated enchantments (`ITM-06`):** `yigd:soulbound` and `yigd:death_sight` stay registered in the `26.4.1` data-driven enchantment registry (keeping world saves valid when toggled), while `enableSoulbound` and `deathSight.enabled` gate their gameplay effects.
- **Spawn-protection bypass (`BLK-11`):** `BLK_BYPASS_SPAWN_PROTECTION` is declared statically on `yigd:grave`, matching upstream's default `overrideSpawnProtection = true`.
- **Dedicated-server runtime overrides (`ITM-02`, `DAT-01`):** `item_set_runtime_props` and `block_set_shape_override` mutate the server JVM's registry instances directly (shared automatically on integrated servers; separate-JVM dedicated-server S2C sync is a future Marrow runtime enhancement).
- **Command `mainCommand` & Brigadier (`CMD-02`):** The declarative `MCMD` v1 tree registers `/yigd` with upstream's default `perm_level` values (`0` for self/latest/lock/unlock/config, `2` for view-user/moderate/restore/rob, `3` for whitelist/delete/reload); `on_command_exec` also enforces configured `commandConfig` levels and `mainCommand`.

## Upstream Bugs and Security Issues Fixed in This Port

1. **`ServerPacketHandler` IDORs:** Enforced `is_owner || is_mod` on `LockGraveC2S`, `GraveOverviewRequestC2S`, `RequestKeyC2S`, and `RequestCompassC2S`, plus server-side `recovery_compass` check on `RequestCompassC2S`.
2. **`AllowGraveGenerationEvent` missing `return false`:** Whitelist/blacklist now actually blocks grave generation.
3. **`GraveComponent.applyToPlayer` typo:** Reads `rob` priority instead of `claim` priority when robbing.
4. **`ServerEventHandler.DISCONNECT` bug:** `sellOutOfflinePeople` no longer deletes unclaimed graves from the backup list, and broadcasts to online players.
5. **`DeathInfoManager.addBackup` eviction order:** Checks `UNCLAIMED` before removing the block so `dropFromOldestWhenDeleted` actually works.
6. **`YigdServerEventHandler` compass consume:** Matches `yigd:grave_id` (not stale `linked_grave`) and consumes only after claim authorization succeeds.
7. **`GraveGenerationEvent` pass 2+:** Never overwrites bedrock, portals, indestructible blocks, block entities, or existing graves.
8. **`YigdClientEventHandler` `OWN_GRAVES`:** No longer clears `isOwner` to `false` when wearing `Death Sight`.
9. **`InventoryComponent.loseRandomItem` & `itemLoss` timing:** Copies 1 item before shrinking, and runs `itemLoss` before splitting soulbound/drop buckets.
10. **`ExpComponent` anti-dupe:** Caps `stored_xp + kept_xp <= original_xp` when `dropPercentage + keepPercentage > 100`.
11. **`YigdCommands.viewLatest` & `showList`:** Returns the newest unclaimed grave (not oldest) and removes the stray literal `%s`.
12. **`GraveOverviewGui` / `GraveSelectionGui` dimension name:** Uses the dimension ID (`minecraft:overworld`), not the registry key (`minecraft:dimension`).
13. **`PlayerSelectionGui` initial filter:** Shows all players with stored grave data on open (matching the initial button label).
14. **`GraveOverrideAreas.y_dependent`:** Checks Y bounds when `y_dependent == true` (upstream inverted the boolean).
15. **`randomSpawn.spawnNbt` sanitization:** Strips `"` and `\` from substituted player names before calling `WorldWrite.spawn_entity_nbt`.
