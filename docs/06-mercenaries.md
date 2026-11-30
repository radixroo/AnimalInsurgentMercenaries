# 06 — Mercenaries

## Entity types

Each merc is its **own entity type** that subclasses the vanilla class, so vanilla combat, animation and rendering are
reused while AI and relations are replaced. Wild vanilla mobs are never modified into mercs and vice versa except by
the desertion conversion (below).

| Merc type id | Class | Extends | Contract | Wage / term |
|---|---|---|---|---|
| `aimmercs:hired_pillager` | `HiredPillager` | `Pillager` | Pillager Contract | 3 |
| `aimmercs:hired_vindicator` | `HiredVindicator` | `Vindicator` | Vindicator Contract | 4 |
| `aimmercs:hired_witch` | `HiredWitch` | `Witch` | Witch Contract | 5 |
| `aimmercs:hired_evoker` | `HiredEvoker` | `Evoker` | Evoker Contract | 8 |
| `aimmercs:hired_ravager` | `HiredRavager` | `Ravager` | Ravager Contract | 12 |
| `aimmercs:hired_vex` | `HiredVex` | `Vex` | (summoned by Hired Evoker) | — |

Stats (health, damage, speed) are vanilla for every type. Mercs are not raid captains and never wear banners.

## Saved data on every merc entity
| Field | Meaning |
|---|---|
| `contractId` | UUID of its contract record in SavedData. |
| `ownerId` | Owner's player UUID (duplicated from the record so AI checks don't need a lookup). |
| `order` | IDLE / FOLLOW / GUARD / STAY. |
| `guardPos` | Guard center (only meaningful for GUARD). |
| `unpaid` | true while the contract is in GRACE (also a synced data field so the client can show particles if desired). |
| `givenWeapon` | true if the main-hand item was given by the player (controls swap return rule). |
| `companyColor` | Dye color id (0–15), synced entity data, used by the overlay renderer. |

The SavedData record is authoritative for status and time. The entity reads `order`, `unpaid` and `companyColor` from
the record whenever the record changes (pushed by the server) and when it loads.

## Universal rules (all merc types)
- **Persistent**: never despawns naturally; not removed in Peaceful difficulty.
- **Never joins raids**, never becomes a raid captain, never picks up items, never collects banners.
- **No drops on death**: no loot table drops, no XP, equipment drop chances 0. (P15, U50)
- **Never prevents sleeping** (P22).
- **Never attacks its owner**, not even in self-defense. The owner can hurt and kill their own mercs ("execute").
- **Friendly fire is on** (U37): projectiles, fangs, splash potions and the Ravager roar hit whatever they physically hit,
  including allies. Only *choosing* an ally as a target is prevented.
- `isAlliedTo(x)` returns true for: its owner, mercs of the same owner, villagers (`AbstractVillager`, which includes
  the Broker and Wandering Trader), iron golems.

## Orders (U27, U28, U30, U31)
| Order | Movement | Engages |
|---|---|---|
| **IDLE** | Wanders loosely (random stroll, staying within ~16 blocks of where it became Idle). | Only entities that hurt it (self-defense), never the owner. |
| **FOLLOW** | Follows the owner like a tamed wolf; stops within ~4 blocks; teleports next to the owner when farther than 12 blocks (P13). | Proactive: hostiles within 16 blocks of itself, plus the extra targets below. |
| **GUARD** | Patrols randomly within 12 blocks (P14) of `guardPos`; returns there when pulled farther than the radius by combat + 8. | Proactive: hostiles that enter the guard radius, plus extra targets. |
| **STAY** | Doesn't move (except knockback). | Hostiles within its attack range (Pillager/Witch/Evoker: their vanilla ranged attack range; Vindicator/Ravager: melee reach, so only things that come adjacent), plus self-defense. |

- New mercs start in **IDLE** at the board.
- **In person:** owner shift-right-clicks with an empty main hand to cycle IDLE → FOLLOW → GUARD → STAY → IDLE.
  Switching to GUARD sets `guardPos` to the merc's current position. The merc plays its ambient sound to acknowledge.
  Non-owners: no effect.
- **Remote:** Job Book sets any order directly. Remote GUARD uses the merc's current position, or its last known
  position if unloaded. If the merc is unloaded, the order is stored on the record and applied when it loads.
- **During GRACE** the merc behaves as IDLE regardless of its stored order and refuses order changes (in-person cycling
  does nothing except the Villager "no" sound; Job Book order buttons are disabled). The stored order resumes when paid.
- **Dimensions (U38):** FOLLOW never teleports across dimensions. While the owner is in another dimension (or offline),
  a FOLLOW merc keeps its FOLLOW order but behaves like STAY at its current spot, and resumes following when the owner is
  back in its dimension and within loaded range. Mercs may still use portals by walking into them, like any mob.
- **Chunk loading (P13):** mercs don't keep chunks loaded. A Following merc left in an unloaded chunk stays there.

## Targeting

### Hostile rule [P8]
An entity is **hostile** to mercs when:
`(entity instanceof Enemy && !(entity instanceof NeutralMob) && !entity.is(#aimmercs:merc_never_target))`
`|| entity.is(#aimmercs:merc_always_target)`
and it is **not** a merc of any owner (non-deserted). Deserters are vanilla mobs, so they are hostile by this rule.

This covers zombies, skeletons, creepers, spiders, slimes, phantoms, blazes, wild Pillagers/Vindicators/Evokers/
Witches/Ravagers/Vexes, hoglins, piglin brutes, etc. It excludes endermen, zombified piglins (`NeutralMob`), and piglins
(tag).

### Extra targets (U34, U35, U36)
Priority order for proactive orders (FOLLOW, GUARD), highest first:
1. Whatever hurt the owner most recently (like `OwnerHurtByTargetGoal`), including neutral mobs and players.
2. Whatever hurt the merc itself (self-defense; applies in all orders including IDLE and GRACE; never the owner).
3. Whatever the owner most recently attacked (like `OwnerHurtTargetGoal`), **excluding** the owner's own mercs and tamed
   pets, villagers and iron golems (P9).
4. Blacklisted players (owner's blacklist) and mercs owned by blacklisted players.
5. Hostiles by the rule above, nearest first.

STAY uses the same list but only for entities within its attack range. IDLE uses only #2.

### Players and PvP [P10]
With `mercsRespectPvp = true` (default) and the server's `pvp` setting off, entries 1, 3 and 4 skip players and
player-owned mercs of other players. Self-defense (#2) against players always applies.

### Never targeted
- The owner. Mercs of the same owner. Villagers, iron golems, the Broker.
- Other players and their mercs, unless reached via #1–#4.
- Melee mercs (Vindicator, Ravager) never pick an entity in `#aimmercs:melee_avoid` (default: creeper) as a target,
  from any source. Ranged/caster mercs may.

## Factions (U32, P20)
| Who | Toward mercs | Mercs toward them |
|---|---|---|
| Villagers | Don't flee from or fear mercs. | Never attack. |
| Iron golems | Never target mercs (unless the merc hurt the golem — vanilla retaliation is allowed). | Never target (but friendly fire can hit them). |
| Wild raiders (Pillager, Vindicator, Evoker, Witch, Ravager, Illusioner, wild Vex) | **Proactively target mercs** as they do players. | Hostile (hostile rule). |
| Other vanilla hostiles | Don't proactively target mercs; retaliate if hit. | Hostile. |
| Owner | — | Never attack. |
| Other players / their mercs | Players may attack; their mercs are passive (they treat this owner as non-blacklisted unless blacklisted). | Passive unless blacklisted or via extra targets. |

Mercs inside a village during a raid fight the raiders. Kills by mercs count for raid progress like any other raider
death (vanilla behavior, no special handling).

## Per-type rules

### Pillager
- Ranged crossbow attack (vanilla `RangedCrossbowAttackGoal`).
- **Equippable:** any item in `#aimmercs:pillager_weapons` (default crossbow, enchantments apply as vanilla mob use).
- Never picks up items (vanilla Pillagers pick some up; disabled).

### Vindicator
- Melee (vanilla).
- **Equippable:** `#aimmercs:vindicator_weapons` (axes, swords). Item attack damage and enchantments apply as vanilla.
- Never targets creepers. The vanilla "Johnny" behavior (name tag) must not make it attack allies: hired Vindicators
  ignore the Johnny flag.

### Evoker
- Casts fangs and summons vexes like vanilla. The "wololo" sheep spell is disabled (no gameplay value, avoids confusion).
- Summoned vexes are **`HiredVex`** entities, not vanilla vexes (P18):
  - Store the Evoker's owner UUID in saved data so they stay friendly after save/load (vanilla vexes don't persist
    their owner).
  - Copy the Evoker's target; otherwise use the same hostile rule; never target allies or the owner.
  - Keep the vanilla limited lifetime and the vanilla cap of summons.
  - Not counted toward the 40-merc limit, have no contract, no Job Book entry, no overlay.
  - If the Evoker deserts, existing HiredVexes simply expire (they keep their remaining lifetime).
- No gear.

### Witch (U53)
- Throws potions like vanilla with a changed potion choice:
  - **Support:** if the owner or one of the owner's mercs within 16 blocks is below 50 % health [planner default P30], throw
    Healing (if target health ≤ 4) else Regeneration at it, with a 3-second cooldown between support throws.
  - **Attack:** at its current enemy, vanilla harmful choices (Harming, Poison, Slowness, Weakness).
  - Support takes priority over attacking when both apply.
- Drinks potions for itself as vanilla (water breathing, fire resistance, healing, speed).
- Friendly fire on: harmful splash can catch allies.
- No gear.

### Ravager (P4, U54)
- Arrives **without a rider**; never accepts riders in v1 (no mob may mount it; players cannot mount it either).
- Melee + roar like vanilla. The roar hurts/knocks back nearby entities per vanilla rules (friendly fire on).
- Breaks leaves exactly like vanilla when `mobGriefing` is true.
- Never targets creepers.
- No gear.

## Weapons (U49, U50, U51, U52)
- Owner right-clicks a Pillager or Vindicator merc while holding an item in its weapon tag:
  1. If the current main-hand item was **player-given**, it is given back to the owner (inventory, or dropped at the
     owner's feet if full).
  2. If it was the **stock** weapon the merc arrived with, it is deleted.
  3. The held item (count 1, with all its components) is moved into the merc's main hand; `givenWeapon = true`.
- Wrong item or wrong merc type: nothing happens. Non-owners: nothing happens. Works in GRACE too (equipping is not an order).
- Weapons never lose durability while held by a merc (vanilla mobs don't wear weapons).
- On **death, desertion, or dismissal** the player-given weapon is lost (death: not dropped; desertion: kept by the wild
  mob with drop chance 0; dismissal: leaves with the merc).
- Evoker, Witch, Ravager: no equippable gear. Armor is out of scope ([14](14-future-ideas.md)).

## Visual distinction (U55, U56)
Every merc renders its vanilla model + vanilla texture, plus an **overlay layer**: a grayscale texture tinted with the
owner's company color (one of the 16 dye colors, set in the Job Book). Changing the company color updates all that
owner's mercs. Default company color for a player who has never set one: **red** (`DyeColor.RED`) [planner default P29].
HiredVex has no overlay. Art requirements: [11](11-assets.md).

## Particles
- **GRACE:** `ParticleTypes.ANGRY_VILLAGER` above the head, a burst of 1–2 particles every 40 ticks, sent from the server
  so all nearby players see it.
- **Arrival / signing:** `HAPPY_VILLAGER` burst at the board.
- **Dismissal despawn:** `POOF` burst (same as Broker leaving).
