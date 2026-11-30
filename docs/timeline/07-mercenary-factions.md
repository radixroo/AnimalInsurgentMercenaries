# Mercenary Factions

**Task type:** Programming

Make the world's other factions treat mercs correctly: wild raiders hunt mercs, iron golems and villagers accept them,
and mercs never join raids ([06 — Factions](../06-mercenaries.md#factions-u32-p20), V1–V3, V6–V8 in
[09](../09-technical-architecture.md#vanilla-behaviors-to-verify-during-implementation)). Implemented generically against
the `Mercenary` interface so the types added later inherit it.

## Scope

- **Alliance (V1/V2):** inspect `AbstractIllager#isAlliedTo` / `Raider` alliance logic in 1.21.1. Ensure merc types are not
  in `ILLAGER_FRIENDS` (or whatever the check uses). If the check is `instanceof`-based, add a mixin returning false when
  exactly one side is a (non-deserted) merc. Record the finding in this file or the decisions log.
- `Mercenary#isAlliedTo` per doc 06: owner, same-owner mercs, `AbstractVillager` (includes the Broker), iron golems.
- **Wild raiders → mercs:** on `EntityJoinLevelEvent`, give every non-merc `Raider` a
  `NearestAttackableTargetGoal` for `Mercenary` entities.
- **Iron golems:** cancel `LivingChangeTargetEvent` when an `IronGolem` targets a merc, unless that merc is the golem's
  last attacker.
- **Safety net:** cancel any merc → ally target change in the same event.
- **Raids (V3):** verify mercs never join a raid, become captain or pick up banners inside an active raid.
- **Villager panic (V6):** verify villagers don't flee mercs (custom types are absent from the hostiles sensor map).
- **Mob cap (V8):** verify 40 persistent MISC mercs don't suppress natural hostile spawning.

## Prerequisites

- [06-mercenary-framework](06-mercenary-framework.md)
- [02-mixin-setup](02-mixin-setup.md)

## Acceptance Criteria

- T-FACTION-1: mercs next to an iron golem and villagers — no hostility either way; villagers don't flee.
- Hitting an iron golem with a merc's attack (e.g. a stray crossbow bolt) lets that golem retaliate against that merc.
- A wild Pillager/Vindicator spawned near a merc proactively attacks it.
- T-FACTION-2 (raider side): in a raid, raiders target mercs and mercs never join the raid or get banners.
- With 40 mercs (via `/aimmercs spawn`) in a loaded area, zombies/skeletons still spawn at night.
- V1, V2, V3, V6, V8 each have a one-line verified outcome noted in the PR.

## Technical Background

- `AbstractIllager` and `Raider` subclasses: hired Pillager/Vindicator/Evoker are `instanceof AbstractIllager`, Witch is a
  `Raider`, Ravager is a `Raider`. Any `instanceof`-based alliance check therefore treats mercs as illager allies.
- `TargetingConditions` (used by `NearestAttackableTargetGoal`) rejects allied targets via `isAlliedTo`, so a target goal
  alone won't work until the alliance is fixed.
- `Mob.targetSelector` / `goalSelector` are accessible from event handlers for adding goals to vanilla mobs (check the
  1.21.1 access level; use an access transformer if protected). Add goals in `EntityJoinLevelEvent` on the server side
  only, and avoid adding duplicates when an entity rejoins (chunk reload).
- `LivingChangeTargetEvent` (game bus): `getEntity()` is the mob changing target, `getNewAboutToBeSetTarget()` is the
  target; `setCanceled(true)` keeps the old target. Golems target via `NearestAttackableTargetGoal` for `Enemy` mobs
  (mercs extend `Monster`, which implements `Enemy`).
- Villager panic uses `VillagerHostilesSensor`, keyed by `EntityType` — new entity types are not included by default.
- Raid participation: `Raider#canJoinRaid`, `Raid#joinRaid`, and `Raider.aiStep` auto-joining near an active raid.
