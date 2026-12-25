# Third-Party Notices

This repository is an **unofficial Marrow port** of **You're in Grave Danger** (`yigd`)
written in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by,
endorsed by, or affiliated with B1n_ry or Mojang Studios.

## Upstream Project

- **Name:** You're in Grave Danger (`yigd`)
- **Author:** B1n_ry
- **Repository:** https://github.com/B1n-ry/Youre-in-grave-danger
- **Pinned branch / tag:** `1.21-fabric` (`1.21.1-2.4.18-fabric`)
- **Pinned commit SHA:** `91d2bd9efb11e52a3a8177c21fe39f2e43591322`
- **License:** MIT License (`Copyright (c) 2021 B1n_ry`)
- **Upstream `LICENSE` git blob SHA:** `dc7436d0d8712dc07d279265a409b8f168a98138`
- **Verbatim copy:** [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM)

## Retained Upstream MIT Assets and Data

The following files were copied from the pinned MIT commit above (with `26.4.1`
schema migrations noted below and zero nested non-permissive licenses found):

- `assets/yigd/textures/item/{death_scroll,grave_key}.png`
- `assets/yigd/textures/gui/{claimed_grave,claimed_grave_cross,destroyed_grave,destroyed_grave_cross,unclaimed_grave,unclaimed_grave_cross,drop_icon,drop_icon_cross,hide_status,show_status,trashcan_icon,trashcan_icon_cross}.png`
- `assets/yigd/lang/{en_us,de_de,es_mx,fr_fr,ko_kr,zh_tw}.json` (all 6 upstream locales; additive UI/command keys added to `en_us.json`)
- `data/yigd/enchantment/soulbound.json` and `death_sight.json` (removed nonexistent `#minecraft:exclusive_set/helmet` for `26.4.1`)
- `data/yigd/recipe/grave.json` (migrated from `recipes/grave.json` and `{"item": ...}` keys to `26.4.1` singular `recipe/` and string keys)
- `data/yigd/loot_table/blocks/grave.json` (migrated to drop `yigd:grave`; Silk Touch metadata copy is handled in `hooks.blood` via `MCP1`)
- `data/yigd/tags/**`, `data/c/tags/block/unbreakable.json`, `data/minecraft/tags/**`, and `data/yigd/custom/{grave_areas,grave_shape,graveyard}.json`

## Excluded Upstream Assets and Clean-Room Replacements

To guarantee zero bundled Mojang-derived artwork, the following upstream PNGs
were **excluded** during the Phase 0 asset audit:

| Excluded upstream file | Reason | Replacement |
| --- | --- | --- |
| `assets/yigd/textures/block/grave.png` | 16x16 ground tile matches vanilla `gravel.png` (PSNR 39.4 dB); headstone uses vanilla `stone.png` style | `models/block/grave.json` references `minecraft:block/gravel` and `minecraft:block/stone` directly from the running game, plus a clean-room MIT `assets/yigd/textures/block/grave_carving.png` (3 carved horizontal lines) |
| `assets/yigd/icon.png` | Rendered from the excluded `grave.png` | Excluded; `docs/cover.webp` is captured live from standalone Marrow on Minecraft `26.4.1` |
| `assets/yigd/textures/gui/enchanted_book_cross.png` | Derived from vanilla `enchanted_book.png` with a red X | Rendered via `Ui.item("minecraft:enchanted_book")` plus clean-room MIT `assets/yigd/textures/gui/cross_overlay.png` |
| `assets/yigd/textures/gui/exp_orb.png` | 360x360 upscaled vanilla-style XP orb | Clean-room MIT 16x16 `assets/yigd/textures/gui/exp_orb.png` |
| `assets/yigd/textures/gui/rob_btn.png` | Derived from rotated vanilla shovel sprite | Rendered via `Ui.item("minecraft:iron_shovel")` |
| `assets/yigd/textures/gui/locked_btn.png` | Closely resembles vanilla `widget/locked_button.png` | Clean-room MIT 16x16 `assets/yigd/textures/gui/locked_btn.png` |
| `assets/yigd/textures/gui/unlocked_btn.png` | Closely resembles vanilla `widget/unlocked_button.png` | Clean-room MIT 16x16 `assets/yigd/textures/gui/unlocked_btn.png` |
| `assets/yigd/textures/gui/restore_btn.png` | 200x200 non-pixel-grid asset | Clean-room MIT 16x16 `assets/yigd/textures/gui/restore_btn.png` |

## Code

All `.blood` source files are clean-room implementations under the MIT License
([`LICENSE`](./LICENSE)), containing zero Fabric, NeoForge, Forge, Quilt,
Cloth Config, LibGui, Mixin, ASM, or reflection dependencies.