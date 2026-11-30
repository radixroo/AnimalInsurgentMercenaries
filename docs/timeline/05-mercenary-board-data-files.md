# Mercenary Board Data Files

**Task type:** Config

Add the data and resource files that make the Mercenary Board craftable, visible and droppable: blockstate, item model,
loot table and recipe ([04 — Items, blocks, tags](../04-items-blocks-tags.md#recipe-planner-default-p1), [11 — Assets](../11-assets.md#block)).

## Scope

- `assets/aimmercs/blockstates/mercenary_board.json` — four `facing` variants rotating `aimmercs:block/mercenary_board`
  by `y` 0 / 90 / 180 / 270 (north / east / south / west).
- `assets/aimmercs/models/item/mercenary_board.json` — `"parent": "aimmercs:block/mercenary_board"`.
- `data/aimmercs/loot_table/blocks/mercenary_board.json` — drops itself (survives explosion condition).
- `data/aimmercs/recipe/mercenary_board.json` — shaped recipe P1:
  ```
  [Planks ][Planks ][Planks ]
  [Paper  ][Emerald][Paper  ]
  [Stick  ][       ][Stick  ]
  ```
  with Planks = `#minecraft:planks`, yields 1.
- Optional recipe advancement so the recipe book unlocks it when the player has an emerald.

Hand-write or datagen (`BlockStateProvider`, `BlockLootSubProvider`, `RecipeProvider`) and commit the output.

## Prerequisites

- [04-mercenary-board-block](04-mercenary-board-block.md)
- [01-mercenary-board-model-and-texture](01-mercenary-board-model-and-texture.md)

## Acceptance Criteria

- T-BOARD-1: crafting with the P1 recipe yields a Mercenary Board (any plank type works).
- The board renders with the owner's model, correctly rotated for all four facings, in world, in hand and in the GUI.
- Breaking the board by hand or by explosion drops one board item.
- No missing-model, recipe or loot table errors in the log.

## Technical Background

- 1.21 data paths are singular: `data/<ns>/recipe/` and `data/<ns>/loot_table/` (older versions used `recipes/` and
  `loot_tables/`).
- 1.21 shaped recipe JSON: `"type": "minecraft:crafting_shaped"`, `"pattern"`, `"key": { "P": { "tag": "minecraft:planks" } }`,
  `"result": { "id": "aimmercs:mercenary_board", "count": 1 }` (result uses `id`, not `item`).
- Block loot tables: `"type": "minecraft:block"` with a pool containing an `item` entry and the
  `minecraft:survives_explosion` condition.
- Blockstate variants: `"facing=north": { "model": "aimmercs:block/mercenary_board" }`, `"facing=east": { ..., "y": 90 }`, etc.
