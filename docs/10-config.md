# 10 — Server config

File: `<world>/serverconfig/aimmercs-server.toml` (NeoForge `ModConfig.Type.SERVER`, synced to clients).
All tick values: 20 ticks = 1 second, 24000 ticks = 1 Minecraft day.

## `[contracts]`
| Key | Default | Range | Meaning |
|---|---|---|---|
| `termLengthTicks` | 72000 | 1200 – 2,400,000 | Length of one paid term (3 days). Grace is also one term. |
| `termClockRequiresOwnerOnline` | false | bool | If true, a contract's clock only advances while its owner is online. |
| `maxMercsPerPlayer` | 40 | 1 – 1000 | Limit on active + posted contracts per player. |
| `boardSlots` | 6 | 1 – 27 | Posted contracts per board. |
| `historySize` | 20 | 0 – 200 | Ended contracts kept per player. |

## `[wages]` (currency per term, items in `#aimmercs:merc_currency`)
| Key | Default | Range |
|---|---|---|
| `pillager` | 3 | 0 – 2304 (36 stacks) |
| `vindicator` | 4 | same |
| `witch` | 5 | same |
| `evoker` | 8 | same |
| `ravager` | 12 | same |

## `[arrival]`
| Key | Default | Range | Meaning |
|---|---|---|---|
| `delayMinTicks` | 1200 | 0 – 72000 | Minimum wait after pinning. |
| `delayMaxTicks` | 3600 | ≥ min | Maximum wait. |
| `spawnDistanceMin` | 24 | 4 – 64 | Blocks from board. |
| `spawnDistanceMax` | 40 | ≥ min, ≤ 96 | |
| `pathTimeoutTicks` | 1200 | 100 – 12000 | Then the merc is placed at the board. |

## `[broker]`
| Key | Default | Range | Meaning |
|---|---|---|---|
| `wanderRadius` | 16 | 4 – 64 | Blocks from the board. |
| `respawnDelayTicks` | 24000 | 0 – 240000 | After Broker death. |
| `firstSpawnDelayTicks` | 100 | 0 – 6000 | After board placement. |
| `priceItem` | `minecraft:emerald` | item id | Cost item of all Broker offers. |
| `priceJobBook` | 5 | 1 – 64 | |
| `pricePillagerContract` | 2 | 1 – 64 | |
| `priceVindicatorContract` | 3 | 1 – 64 | |
| `priceWitchContract` | 4 | 1 – 64 | |
| `priceEvokerContract` | 6 | 1 – 64 | |
| `priceRavagerContract` | 8 | 1 – 64 | |
| `xpJobBook` | 5 | 0 – 250 | XP per purchase. |
| `xpPillagerContract` | 5 | 0 – 250 | |
| `xpVindicatorContract` | 10 | 0 – 250 | |
| `xpWitchContract` | 15 | 0 – 250 | |
| `xpEvokerContract` | 20 | 0 – 250 | |
| `xpRavagerContract` | 20 | 0 – 250 | |

Level thresholds are vanilla (10 / 70 / 150 / 250) and not configurable in v1.
Broker prices are capped at 64 because a merchant offer's cost is a single item stack.

## `[behavior]`
| Key | Default | Range | Meaning |
|---|---|---|---|
| `guardRadius` | 12 | 2 – 64 | Guard patrol radius. |
| `followTeleportDistance` | 12 | 6 – 64 | Follow teleport threshold. |
| `proactiveSearchRadius` | 16 | 4 – 48 | How far Follow/Guard mercs look for hostiles. |
| `mercsRespectPvp` | true | bool | When server PvP is off, mercs don't target players except in self-defense. |
| `witchSupportHealthFraction` | 0.5 | 0.05 – 1.0 | Ally health fraction below which a hired Witch throws support potions. |
| `witchSupportCooldownTicks` | 60 | 0 – 1200 | Between support throws. |
