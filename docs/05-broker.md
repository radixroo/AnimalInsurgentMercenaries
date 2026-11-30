# 05 — Broker

The Broker is a neutral, illager-looking trader bound to one Mercenary Board. It is the only source of the
Job Book and contracts.

## Identity
| Property | Value |
|---|---|
| Entity id | `aimmercs:broker` |
| Base class | `AbstractVillager` (gives `Merchant`, `MerchantOffers`, trading player handling, `MerchantMenu`). Not a `Raider`, not an `Enemy`. |
| Model | Own model class using the vanilla illager geometry (`IllagerModel.createBodyLayer()` for the layer definition). A separate model class is needed because `IllagerModel`'s type parameter is bound to `AbstractIllager`. Arms crossed when idle, like a Vindicator/Pillager. |
| Texture | `textures/entity/broker.png` (64×64, supplied by owner). |
| Health | 20 (vanilla villager). |
| Persistence | Always persistent (`setPersistenceRequired`), never despawns naturally. |
| Category | `MobCategory.MISC` (never spawns naturally). |

## Spawning and lifecycle
- **One Broker per board.** The board stores the Broker's UUID.
- **First spawn:** 100 ticks after the board is placed (P6), on a valid standing spot within 2–8 blocks of the board
  (solid block below, 2 free blocks above). If no spot is found, retry every 100 ticks.
- **Respawn after death:** when the Broker dies, the board sets `brokerRespawnAtGameTime = now + 24000` (1 Minecraft day,
  configurable). When that time has passed and the board is loaded, a new Broker spawns as above. If the board is unloaded
  at that moment, the spawn happens next time the board ticks.
- **Board missing:** if the Broker finds its board gone (checked every 100 ticks while loaded, or when the board is
  broken), it despawns with poof particles ("leaves").
- **Duplicate guard:** if the board's chunk loads and its stored Broker UUID belongs to a living Broker elsewhere,
  no new one spawns. If the UUID is stale (entity not found after the board's chunk and surroundings have been loaded for
  200 ticks), the board treats the Broker as missing and schedules a respawn as if it had died.

## Behavior
- Wanders within **16 blocks** of the board (`restrictTo(boardPos, 16)`), stays inside at night like villagers do
  (go to nearest roofed spot if any, otherwise stand near the board).
- Flees from hostile mobs (vanilla `AvoidEntityGoal` for zombies and wild raiders, like the Wandering Trader).
- Is killable by anything. It is an ally of mercs (they treat it like a villager).
- Zombies and wild raiders target it as they target `AbstractVillager`s (vanilla goals already do this). That is intended.
- Does not breed, does not take a job, does not sleep in beds, does not gossip, does not convert into a zombie villager.

## Trading
- **Owner only:** if anyone other than the board's owner right-clicks, the Broker shakes its head (vanilla
  "no" sound + head shake) and no screen opens.
- Uses the standard merchant screen (`MerchantMenu`) with the level progress bar shown.
- **Offers are built from the owner's per-player broker progress** (stored in SavedData, not on the entity), so a
  respawned Broker or one at another board shows the same level.
- **Unlimited uses**: offers never lock, never restock, no price changes from demand or reputation.

### Unlock ladder (U21, prices configurable)
| Level | XP needed (vanilla thresholds) | New offer | Price |
|---|---|---|---|
| 1 Novice | 0 | Job Book | 5 emeralds |
| 1 Novice | 0 | Pillager Contract | 2 emeralds |
| 2 Apprentice | 10 | Vindicator Contract | 3 emeralds |
| 3 Journeyman | 70 | Witch Contract | 4 emeralds |
| 4 Expert | 150 | Evoker Contract | 6 emeralds |
| 5 Master | 250 | Ravager Contract | 8 emeralds |

Higher levels keep all lower offers.

### XP per purchase [planner default P5]
| Offer | XP |
|---|---|
| Job Book | 5 |
| Pillager Contract | 5 |
| Vindicator Contract | 10 |
| Witch Contract | 15 |
| Evoker Contract | 20 |
| Ravager Contract | 20 |

Example: 2 Pillager Contracts → Apprentice (10 XP). XP keeps accumulating past 250 but has no further effect.
Level-up is immediate on purchase (no villager-style delayed level-up), with the vanilla level-up particles.
