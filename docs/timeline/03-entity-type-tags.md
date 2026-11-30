# Entity Type Tags

**Task type:** Config

Create the entity type tag files used by merc targeting ([04 — Items, blocks, tags](../04-items-blocks-tags.md#entity-type-tags),
[06 — Mercenaries](../06-mercenaries.md#hostile-rule-p8)).

## Scope

Files under `data/aimmercs/tags/entity_type/` (hand-written or produced by an `EntityTypeTagsProvider` in datagen):

| Tag | Contents |
|---|---|
| `merc_never_target.json` | `minecraft:piglin` |
| `merc_always_target.json` | empty `values` list |
| `melee_avoid.json` | `minecraft:creeper` |
| `mercenaries.json` | empty `values` list for now |

`mercenaries` is intentionally empty here because no merc entity types exist yet. **Each task that registers a merc entity
type appends its id** ([06-mercenary-framework](06-mercenary-framework.md), [09-hired-evoker-and-vex](09-hired-evoker-and-vex.md),
[09-hired-witch](09-hired-witch.md), [09-hired-ravager](09-hired-ravager.md)).

Not covered: item tags ([04-item-tags-and-models](04-item-tags-and-models.md)).

## Prerequisites

- [02-registry-scaffolding](02-registry-scaffolding.md) (provides the `TagKey` constants)

## Acceptance Criteria

- Worlds load with no tag parsing errors in the log.
- In-game, `/execute if entity @e[type=#aimmercs:melee_avoid]` matches creepers and
  `@e[type=#aimmercs:merc_never_target]` matches piglins.
- A datapack can add entries to `merc_always_target` / `merc_never_target` without replacing the defaults
  (`"replace": false`).

## Technical Background

- Tag JSON format: `{ "replace": false, "values": ["minecraft:piglin"] }`. Optional entries use
  `{ "id": "othermod:mob", "required": false }` so missing mods don't break loading.
- 1.21 uses the **singular** folder name `tags/entity_type/` (older tutorials show `entity_types`).
- A tag that references an unregistered id fails to load and logs an error, which is why `mercenaries` must only list
  types that already exist.
- Tags are reloadable data: `/reload` re-reads them; code must check tags at use time (`entity.getType().is(tag)`), never
  cache membership at startup.
