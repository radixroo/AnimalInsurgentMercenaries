# Grace Effects

**Task type:** Programming

Make unpaid (GRACE) mercs look and act unpaid: angry particles, forced Idle behavior and refusal of orders, all reversed
when back pay arrives ([07 — Grace](../07-contracts-and-payment.md#grace-u40-u41), [06 — Orders](../06-mercenaries.md#orders-u27-u28-u30-u31),
[06 — Particles](../06-mercenaries.md#particles)).

## Scope

- On ACTIVE → GRACE (clock) the record change pushes `unpaid = true` to a loaded merc; on load the merc reads it from the
  record.
- While `unpaid`: effective order IDLE (stored order kept), in-person order cycling refused with `SoundEvents.VILLAGER_NO`,
  `ContractService.setOrder` rejected.
- Server-sent `ANGRY_VILLAGER` burst of 1–2 particles above the head every 40 ticks (P38).
- Still defends itself, can be equipped, paid and dismissed.
- On GRACE → ACTIVE (payment): `unpaid = false`, particles stop, stored order resumes (GUARD resumes at its old
  `guardPos`).

## Prerequisites

- [06-contract-clock](06-contract-clock.md)
- [07-mercenary-orders](07-mercenary-orders.md)

## Acceptance Criteria

- T-CLOCK-1: spawn a merc, `/aimmercs time <c> 100`, wait 5 s → state GRACE, angry particles visible to all nearby
  players, merc behaves Idle.
- Shift-right-clicking an unpaid merc plays the "no" sound and doesn't change the order.
- An unpaid merc still fights back when hit.
- Paying (via the action from [08-job-book-server-actions](08-job-book-server-actions.md) once available, or
  `/aimmercs time <c> 72000` now) restores the stored order and stops particles.
- A merc unloaded when it entered grace shows particles and Idle behavior as soon as it loads.

## Technical Background

- `serverLevel.sendParticles(ParticleTypes.ANGRY_VILLAGER, x, y + height + 0.3, z, count, 0.2, 0.1, 0.2, 0)` broadcasts to
  players tracking the chunk; client-side particle spawning would only show for one client.
- Use `tickCount % 40` (plus a per-entity offset) in `aiStep`/`customServerAiStep` on the server side.
- Gating goals on the effective order: each order goal's `canUse()`/`canContinueToUse()` checks
  `MercCommon.effectiveOrder()`, so flipping `unpaid` stops/starts the right goals without re-registering them.
