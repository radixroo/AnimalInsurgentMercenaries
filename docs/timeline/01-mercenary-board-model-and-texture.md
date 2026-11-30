# Mercenary Board Model and Texture

**Task type:** Asset

Model and texture the Mercenary Board block: a wall-mounted or free-standing notice board with horizontal facing, like a
lectern ([04 — Items, blocks, tags](../04-items-blocks-tags.md#mercenary-board-block--block-entity), [11 — Assets](../11-assets.md#block)).

## Scope

- `src/main/resources/assets/aimmercs/models/block/mercenary_board.json` — block model (Blockbench export is fine).
- `src/main/resources/assets/aimmercs/textures/block/mercenary_board.png` plus any extra face textures the model needs
  (e.g. `mercenary_board_side.png`).

Not covered: the blockstate file and item model (written by the developer in
[05-mercenary-board-data-files](05-mercenary-board-data-files.md)), the block's code.

## Prerequisites

- None.

## Acceptance Criteria

- The model faces **north** in its unrotated form, so the blockstate can rotate it with `y` = 0 / 90 / 180 / 270.
- The model fits inside one block space (0–16 on every axis) and declares a `particle` texture.
- Textures are 16×16 (or a power-of-two multiple such as 32×32) and are referenced as `aimmercs:block/<name>`.
- The design reads as a "notice board for hiring" (posts, paper notes, pins) and is visually distinct from a lectern.
- Files are committed at the paths above.

## Technical Background

- Block models are JSON under `assets/<modid>/models/block/`. Texture references in the model omit the `textures/`
  prefix and `.png` suffix (`"aimmercs:block/mercenary_board"`).
- Blockbench's "Java Block/Item" format exports directly to this JSON format; keep elements inside 0–16 or the model may
  clip or be culled incorrectly.
- Non-full-cube models should not occlude neighbours; the developer will mark the block `noOcclusion()`, so the model can
  have transparent gaps.
- The item form of the board will use this same model (`"parent": "aimmercs:block/mercenary_board"`); consider adding a
  `display` section so it looks good in the hand and GUI.
