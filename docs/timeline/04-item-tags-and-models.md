# Item Tags and Models

**Task type:** Config

Create the item tag files and the item model JSONs for the Job Book and the five contracts
([04 — Items, blocks, tags](../04-items-blocks-tags.md#item-tags), [11 — Assets](../11-assets.md#items-1616)).

## Scope

Item tags under `data/aimmercs/tags/item/`:

| Tag | Contents |
|---|---|
| `merc_currency.json` | `minecraft:emerald` |
| `pillager_weapons.json` | `minecraft:crossbow` |
| `vindicator_weapons.json` | `#minecraft:axes`, `#minecraft:swords` |
| `contracts.json` | the five `aimmercs:*_contract` items |

Item models under `assets/aimmercs/models/item/`: `job_book.json` and the five `*_contract.json`, each
`"parent": "minecraft:item/generated"` with `layer0` → `aimmercs:item/<name>`.

Either hand-write the files or add `ItemTagsProvider` / `ItemModelProvider` to datagen and commit the generated output.

Not covered: the board's item model ([05-mercenary-board-data-files](05-mercenary-board-data-files.md)); entity tags
([03-entity-type-tags](03-entity-type-tags.md)).

## Prerequisites

- [03-job-book-and-contract-items](03-job-book-and-contract-items.md)
- [01-item-textures](01-item-textures.md)

## Acceptance Criteria

- All six items render with their textures in the inventory and in hand (no purple/black missing-texture cube).
- No tag or model loading errors in the log.
- `/give @s aimmercs:vindicator_contract` + a test with `/execute if items entity @s weapon.mainhand #aimmercs:contracts`
  succeeds; likewise a crossbow matches `#aimmercs:pillager_weapons` and a netherite sword matches
  `#aimmercs:vindicator_weapons`.
- A datapack can append to `merc_currency` without replacing emeralds (`"replace": false`).

## Technical Background

- 1.21 data folder names are **singular**: `tags/item/`, not `tags/items/`.
- Tag entries can reference other tags with a `#` prefix (`"#minecraft:axes"`), which keeps modded axes/swords working.
- Item models live under `assets/<ns>/models/item/<item_id>.json`; in 1.21.1 the game looks up the model by the item's
  registry name automatically (no separate item-definition file, which only arrives in 1.21.4).
- Datagen: `GatherDataEvent` (mod bus) → `event.getGenerator().addProvider(event.includeServer(), new ModItemTagsProvider(...))`
  and `event.includeClient()` for models; run `gradlew runData`, output goes to `src/generated/resources/`.
