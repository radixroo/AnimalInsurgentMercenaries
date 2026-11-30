# Desertion

**Task type:** Programming

When grace runs out, convert the merc back into its wild vanilla type — immediately if loaded, on next load otherwise
([07 — Desertion](../07-contracts-and-payment.md#desertion-u42-p17), U42, P17,
[09 — Desertion conversion](../09-technical-architecture.md#desertion-conversion)).

## Scope

- Fill the `ContractService.desert(record)` entity hook from [06-contract-clock](06-contract-clock.md):
  - Loaded merc: convert to the vanilla type (`HiredPillager` → `minecraft:pillager`, … `HiredRavager` →
    `minecraft:ravager`) keeping position, rotation, health and main-hand item; the new mob has default vanilla AI, is
    **not** persistent, main-hand drop chance 0.
  - Unloaded merc: `pendingAction = DESERT`; conversion runs when the merc next loads (before orphan discard would
    remove it).
- Record → DESERTED, moved to history with last known position (already done by the clock; verify ordering).
- Existing HiredVexes of a deserting Evoker are left to expire.
- Deserters are vanilla mobs: they prevent sleeping, despawn normally and are hostile by the merc hostile rule.

## Prerequisites

- [06-contract-clock](06-contract-clock.md)
- [09-hired-evoker-and-vex](09-hired-evoker-and-vex.md), [09-hired-witch](09-hired-witch.md),
  [09-hired-ravager](09-hired-ravager.md) (all five conversions)

## Acceptance Criteria

- T-CLOCK-2: in grace, `/aimmercs tick 72000` → the merc converts to its vanilla type and attacks the owner; record
  DESERTED.
- T-CLOCK-4: owner far away so the merc chunk unloads; `/aimmercs tick` past desertion; owner returns → the merc deserts
  as soon as it loads.
- A deserted Vindicator holding a player-given netherite sword never drops it on death.
- The deserter can despawn when the player moves far away (not persistent).
- Works for all five types; the owner's other mercs then treat the deserter as hostile.

## Technical Background

- `Mob#convertTo(EntityType<T>, boolean keepEquipment)` creates the new mob, copies position, rotation, custom name,
  equipment (if requested) and fires NeoForge's `LivingConversionEvent.Pre/Post`; it discards the old entity. Copy health
  manually afterwards; then `setPersistenceRequired` must **not** be set — vanilla `convertTo` copies persistence from the
  source, so clear it explicitly (verify the field/accessor available in 1.21.1, e.g. via an access transformer on
  `Mob.persistenceRequired`).
- `setDropChance(EquipmentSlot.MAINHAND, 0f)` on the new mob.
- Conversion on load: `EntityJoinLevelEvent` for a merc with `pendingAction = DESERT`; conversion adds a new entity, so
  defer it to the next server tick rather than adding entities from inside the join event.
- `convertTo` returns null if the conversion is cancelled by another mod's event; fall back to discarding the merc.
