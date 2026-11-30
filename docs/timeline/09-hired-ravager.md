# Hired Ravager

**Task type:** Programming

Add the Hired Ravager: vanilla melee and roar, no riders of any kind, vanilla leaf breaking under `mobGriefing`
([06 — Ravager](../06-mercenaries.md#ravager-p4-u54), P4, P35). Part of milestone M4.

## Scope

- `HiredRavager extends Ravager` (`aimmercs:hired_ravager`) with every framework override, orders, factions and
  targeting; no gear.
- Never accepts passengers (mobs or players); arrives and spawns without a rider.
- Never targets `#aimmercs:melee_avoid` (creepers) — covered by targeting; verify.
- Roar and block breaking stay vanilla (friendly fire on, V4).
- Renderer (`RavagerRenderer` based), spawn egg, lang name, add to `#aimmercs:mercenaries`, `MercType.RAVAGER` mapping.

## Prerequisites

- [08-mercenary-targeting](08-mercenary-targeting.md)
- [07-mercenary-factions](07-mercenary-factions.md)
- [07-mercenary-orders](07-mercenary-orders.md)

## Acceptance Criteria

- T-TYPE-3: with `mobGriefing` true the Ravager merc breaks leaves while moving; with false it does not.
- T-TYPE-4: a player cannot mount it; a wild Pillager in a raid cannot mount it.
- The roar knocks back nearby entities including allies (accepted).
- Never targets creepers.
- M3 tests pass for the Ravager: T-ORDER-1..6, T-TARGET-1..3, T-FACTION-1..4.

## Technical Background

- Rider prevention: override `canAddPassenger(Entity)` → false (covers `startRiding` from both mobs and commands that
  respect it). Raids mount riders via `Raid#spawnGroup` calling `startRiding`, which checks `canAddPassenger`.
- Vanilla Ravager leaf breaking is in `Ravager#aiStep` gated by `EventHooks.canEntityGrief` / the `mobGriefing` game rule.
- `Ravager` extends `Raider`; it's `instanceof Enemy` like the other mercs.
- Attributes: `Ravager.createAttributes()`; dimensions 1.95 × 2.2.
