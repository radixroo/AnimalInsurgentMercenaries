# Mercenary Targeting

**Task type:** Programming

Give mercs their target selection: the hostile rule, the prioritized extra targets, per-order engagement ranges, and the
never-target rules ([06 — Targeting](../06-mercenaries.md#targeting)). Blacklist and PvP rules are added in
[09-blacklist-and-pvp-targeting](09-blacklist-and-pvp-targeting.md).

## Scope

- Hostile rule (P8): `(Enemy && !NeutralMob && !#merc_never_target) || #merc_always_target`, excluding non-deserted mercs
  of any owner, evaluated at use time. Radius `behavior.proactiveSearchRadius`.
- Target goals in `entity/merc/goal/`, priority highest first:
  1. Owner-hurt-by (whatever last hurt the owner, incl. neutral mobs and players).
  2. Self-defense (whatever hurt the merc; never the owner) — active in every order including IDLE/GRACE.
  3. Owner-hurt-target (whatever the owner last attacked), excluding the owner's mercs and tamed pets, villagers and iron
     golems (P9).
  4. *(reserved for blacklist — next task)*
  5. Nearest hostile.
- Order gating: FOLLOW/GUARD use 1–5 (GUARD only for targets inside the guard radius); STAY uses 1–5 limited to its
  attack range (Pillager/Witch/Evoker ranged range, Vindicator/Ravager melee reach); IDLE uses only 2.
- Never-target: owner, same-owner mercs, villagers, iron golems, the Broker; melee mercs (Vindicator, Ravager) never pick
  `#aimmercs:melee_avoid`.
- Vindicator "Johnny" flag has no effect (no vanilla target goals remain).
- Applies to Pillager and Vindicator now; per-type tasks reuse it.

## Prerequisites

- [07-mercenary-orders](07-mercenary-orders.md)
- [07-mercenary-factions](07-mercenary-factions.md) (alliance fix, so wild raiders are valid targets)
- [03-entity-type-tags](03-entity-type-tags.md)

## Acceptance Criteria

Pass for Pillager and Vindicator mercs:

- T-ORDER-4: Guard; walk away; a zombie spawned inside the radius is attacked; the merc returns to the guard point.
- T-ORDER-5: Stay; a zombie at 20 blocks is shot by a Pillager when in range; a Vindicator only hits it when adjacent.
- T-ORDER-6: Idle; a nearby zombie is ignored until it hits the merc.
- T-TARGET-1: Follow; endermen, zombified piglins and piglins are ignored unless they hurt the owner/merc.
- T-TARGET-2: owner hits a cow → merc attacks the cow; owner hits a villager → merc does not.
- T-TARGET-3: a Vindicator merc never targets a creeper; a Pillager merc does.
- T-FACTION-2 (merc side): in a raid, mercs fight the raiders.
- The owner hitting their own merc never makes it (or other mercs) retaliate against the owner.

## Technical Background

- Vanilla references: `OwnerHurtByTargetGoal` / `OwnerHurtTargetGoal` (require `TamableAnimal`, so reimplement using
  `owner.getLastHurtByMob()` + `getLastHurtByMobTimestamp()` and `owner.getLastHurtMob()` + `getLastHurtMobTimestamp()`),
  `HurtByTargetGoal` (call `setAlertOthers` off), `NearestAttackableTargetGoal` with a custom predicate.
- `TargetingConditions.forCombat().range(r).selector(predicate)` for custom filters; it already ignores invisible/creative
  players and allied entities.
- `Mob#getAttackReachSqr` / `isWithinMeleeAttackRange(LivingEntity)` (1.20.5+) for melee reach; ranged range comes from
  the vanilla goal parameters (e.g. `RangedCrossbowAttackGoal` range 8 blocks for Pillagers — verify).
- `Enemy` and `NeutralMob` are marker interfaces; `ZombifiedPiglin` and `EnderMan` implement `NeutralMob`.
- `TamableAnimal#isOwnedBy(owner)` / `OwnableEntity#getOwnerUUID()` to detect the owner's pets.
