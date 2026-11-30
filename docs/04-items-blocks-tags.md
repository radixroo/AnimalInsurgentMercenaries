# 04 — Items, blocks and tags

All ids are in the `aimmercs` namespace.

## Items

| Id | Name | Stack | Source | Use |
|---|---|---|---|---|
| `job_book` | Job Book | 1 | Broker, Novice, 5 emeralds | Right-click opens the Job Book screen ([08](08-ui.md)). Holds no data itself. |
| `pillager_contract` | Pillager Contract | 16 | Broker, Novice, 2 em | Pinned to a board to hire a Pillager. |
| `vindicator_contract` | Vindicator Contract | 16 | Broker, Apprentice, 3 em | Hires a Vindicator. |
| `witch_contract` | Witch Contract | 16 | Broker, Journeyman, 4 em | Hires a Witch. |
| `evoker_contract` | Evoker Contract | 16 | Broker, Expert, 6 em | Hires an Evoker. |
| `ravager_contract` | Ravager Contract | 16 | Broker, Master, 8 em | Hires a Ravager. |
| `mercenary_board` | Mercenary Board | 64 | Crafting | Block item. |

- Contract items have no use outside the board (right-clicking anything else does nothing).
- A contract item's merc type is fixed by its item id; contracts carry no data components.
- Tooltip on each contract: merc type and its current per-term wage (read from server config, synced).
- Contracts and the Job Book are not craftable and appear in no loot tables. They go in the mod's creative tab.

## Mercenary Board (block + block entity)

| Property | Value |
|---|---|
| Id | `mercenary_board` |
| Shape | Wall-mounted or free-standing notice board; horizontal facing (like a lectern). Model supplied by owner ([11](11-assets.md)). |
| Material | Wood-like: axe tool, hardness 2.5, flammable like planks. |
| Block entity | `MercenaryBoardBlockEntity` |
| Drops | Itself. |

### Recipe [planner default P1]
```
[Planks ][Planks ][Planks ]
[Paper  ][Emerald][Paper  ]
[Stick  ][       ][Stick  ]
```
"Planks" = item tag `#minecraft:planks`. Shaped recipe, yields 1.

### Block entity data (saved)
| Field | Meaning |
|---|---|
| `owner` | UUID of the placer (set on placement; a board placed by a non-player, e.g. a dispenser, has no owner and is inert). |
| `boardId` | UUID identifying this board in the board registry ([09](09-technical-architecture.md)). |
| `slots[6]` | Contract record ids of POSTED / EN_ROUTE contracts (the records themselves live in SavedData). |
| `brokerUuid` | Current Broker entity, if any. |
| `brokerRespawnAtGameTime` | Game time at which a replacement Broker may spawn (−1 if none pending). |

### Interactions
- **Owner right-click:** opens the Board screen with pin/cancel controls ([08](08-ui.md)).
- **Anyone else right-click:** opens the same screen read-only (no pin/cancel).
- **Placed:** registers in the board registry; schedules the first Broker spawn (100 ticks, P6).
- **Broken (by anyone, by any means including explosions) [P2, P3]:**
  - Every POSTED / EN_ROUTE contract on it becomes CANCELLED; escrow emeralds drop as items at the board position;
    contract items are not returned; an EN_ROUTE merc is removed (discarded, no particles needed).
  - The Broker "leaves": despawns with poof particles.
  - Unregisters from the board registry.
  - Already-Active mercs are unaffected (they belong to the Job Book, not the board).

## Tags

### Item tags
| Tag | Default contents | Purpose |
|---|---|---|
| `aimmercs:merc_currency` | `minecraft:emerald` | What wages, escrow and refunds are paid in. All code reads currency only through this tag. If multiple items are in the tag, any of them counts 1:1; refunds/drops always use the **first** entry of the tag. |
| `aimmercs:pillager_weapons` | `minecraft:crossbow` | Items a Pillager merc accepts. |
| `aimmercs:vindicator_weapons` | `#minecraft:axes`, `#minecraft:swords` | Items a Vindicator merc accepts. |
| `aimmercs:contracts` | the five contract items | Items accepted in board slots. |

The Broker's trade prices are always **emeralds** (`minecraft:emerald`), not the currency tag, because they are merchant offers with a fixed cost item. If the currency is later changed, the Broker offers change via config (see [10](10-config.md) `broker.priceItem`).

### Entity type tags
| Tag | Default contents | Purpose |
|---|---|---|
| `aimmercs:mercenaries` | all five hired types + `hired_vex` | "Is this a merc?" checks. |
| `aimmercs:merc_never_target` | `minecraft:piglin` | Excluded from the hostile rule ([06](06-mercenaries.md)). |
| `aimmercs:merc_always_target` | (empty) | Added to the hostile rule (for modded mobs the rule misses). |
| `aimmercs:melee_avoid` | `minecraft:creeper` | Melee mercs never pick these as targets. |
