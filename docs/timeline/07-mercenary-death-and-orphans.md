# Mercenary Death and Orphans

**Task type:** Programming

Handle merc death and stale merc entities: death ends the contract permanently, and any merc whose record is missing or
already ended is discarded when it loads ([07 — Death](../07-contracts-and-payment.md#death-u44),
[07 — Orphan safety](../07-contracts-and-payment.md#orphan-safety)).

## Scope

- `LivingDeathEvent` on a merc → `ContractService.die(record, deathMessage, pos, dim)`: record → DEAD with the death
  message and position, moved to history, stops counting toward the limit. Works for ACTIVE, GRACE and EN_ROUTE (the last
  consumes escrow, P23).
- No drops, no XP (already zero from the framework; verify nothing else drops, e.g. Pillager inventory).
- On `EntityJoinLevelEvent` (server): a merc whose `contractId` has no record, or whose record is in an ended state, or
  whose record's `entityId` is a different UUID, is discarded silently.
- An ACTIVE/GRACE record whose entity can't be found is never auto-ended.
- `HiredVex` is exempt from contract checks (it has none); handled in its own task.

## Prerequisites

- [06-mercenary-framework](06-mercenary-framework.md)

## Acceptance Criteria

- T-LIFE-3: a merc killed by a skeleton drops nothing; `/aimmercs list` and the Job Book history show DEAD with the death
  message and position.
- Killing a merc frees a slot toward the 40 limit immediately.
- A spawn-egg merc (no record) is discarded as soon as it enters the world.
- After `/aimmercs reset <player>` while that player's merc chunk is unloaded, the merc is discarded when the chunk loads.
- Duplicating a merc (e.g. a copied chunk from a backup) results in only the record's own entity surviving.

## Technical Background

- `LivingDeathEvent` fires server-side before the entity is removed; `entity.getCombatTracker().getDeathMessage()`
  gives the localized death message `Component`.
- `EntityJoinLevelEvent` is cancellable; cancelling prevents the entity from being added (use this, or `discard()` on
  the next tick — discarding inside the join event can cause issues for chunk-loaded entities, so cancelling is preferred).
- `LivingDropsEvent` / `LivingExperienceDropEvent` can be used as an extra guard to ensure nothing drops.
