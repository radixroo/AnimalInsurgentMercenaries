# Hired Evoker and Vex

**Task type:** Programming

Add the Hired Evoker and the Hired Vex it summons ([06 — Evoker](../06-mercenaries.md#evoker), P18, P34). Part of
milestone M4.

## Scope

- `HiredEvoker extends Evoker` (`aimmercs:hired_evoker`) with every framework override, orders, factions and targeting
  from earlier tasks; no gear; no stock weapon.
- Spell goals: keep fang attack and vex summoning; **remove** the wololo (sheep color) spell; summoning creates
  `HiredVex` instead of vanilla vexes.
- `HiredVex extends Vex` (`aimmercs:hired_vex`): saves the owner UUID (and the summoning Evoker's UUID) so it stays
  friendly after save/load; copies the Evoker's target, otherwise uses the hostile rule; never targets allies or the
  owner; keeps vanilla limited lifetime and summon cap. No contract, not counted toward the limit, no Job Book entry,
  no overlay. Exempt from orphan discard (has no contract), but discard if its owner UUID is missing.
- If the Evoker deserts or dies, existing HiredVexes keep their remaining lifetime and then expire.
- Renderers (`EvokerRenderer`, `VexRenderer` based), attributes, spawn eggs, lang names; add both ids to
  `#aimmercs:mercenaries`; `MercType.EVOKER → hired_evoker` mapping so `/aimmercs spawn evoker` works.

## Prerequisites

- [08-mercenary-targeting](08-mercenary-targeting.md)
- [07-mercenary-factions](07-mercenary-factions.md)
- [07-mercenary-orders](07-mercenary-orders.md)

## Acceptance Criteria

- T-TYPE-1: an Evoker merc fights zombies with fangs and vexes; save and reload mid-fight; the vexes remain friendly.
- The Evoker never casts the sheep spell near blue sheep.
- M3 tests pass for the Evoker: T-ORDER-1..6, T-TARGET-1..2, T-FACTION-1..4.
- Vexes never target the owner, the owner's other mercs, villagers or iron golems.
- Hired Vexes expire after their vanilla lifetime and never appear in `/aimmercs list` or the merc count.

## Technical Background

- Evoker spell goals are private inner classes (`Evoker.EvokerSummonSpellGoal`, `EvokerWololoSpellGoal`,
  `EvokerAttackSpellGoal`, `EvokerCastingSpellGoal`) extending the protected `SpellcasterIllager.SpellcasterUseSpellGoal`.
  Either reimplement them in the merc package or widen access with the access transformer from
  [02-mixin-setup](02-mixin-setup.md). The summon goal creates `EntityType.VEX`, so it must be replaced, not reused.
- Vanilla `Vex` stores its owner as a transient `Mob owner` field (not saved), `setBoundOrigin`, `setLimitedLife(ticks)`;
  its target goals target players and copy the owner's target (`VexCopyOwnerTargetGoal`). Replace target goals entirely.
- Evoker fangs (`EvokerFangs`) skip entities allied to the caster (V11) — accepted vanilla behavior.
- Vex dimensions/attributes: `Vex.createAttributes()`; `EntityType.Builder.of(HiredVex::new, MobCategory.MISC).sized(0.4F, 0.8F).fireImmune()`.
