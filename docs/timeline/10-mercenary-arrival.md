# Mercenary Arrival

**Task type:** Programming

Turn a posted contract into a working merc: the arrival timer, spawning out of the owner's sight, the walk to the board,
signing, the path timeout, and the EN_ROUTE edge cases ([07 — Arrival](../07-contracts-and-payment.md#arrival-u16-p7), P7,
P23, P24, P33). Completes milestone M5.

## Scope

- Board ticker counts down `arrivalTicksLeft` of each POSTED record on that board (only while the board's chunk is
  loaded).
- At 0: choose a spawn point `spawnDistanceMin`–`spawnDistanceMax` blocks away in a random horizontal direction on a
  valid surface, not visible from the owner's eyes when the owner is in the same dimension within 64 blocks. Up to 20
  candidates per tick for up to 100 ticks; fallback to the farthest valid spot found, else at the board.
- Spawn the merc of the record's type with stock equipment, record → EN_ROUTE with `entityId` set.
- EN_ROUTE behavior: a top-priority walk-to-board goal; ignores combat unless attacked.
- Signing: within 3 blocks of the board, or after `pathTimeoutTicks` loaded ticks (teleport next to the board): escrow
  consumed, `remainingTicks = termLength`, record → ACTIVE, order IDLE, board slot cleared, `HAPPY_VILLAGER` burst at the
  board. Timeout counts only while the merc is loaded; walking resumes after reload.
- EN_ROUTE edge cases via the hooks from earlier tasks: killed → DEAD (no refund); cancelled by owner → merc removed
  silently, escrow refunded; board broken → merc removed silently, escrow dropped at the board.
- `/aimmercs arrive <board pos>` sets all POSTED arrival timers on that board to 0.

## Prerequisites

- [06-pinning-and-cancellation](06-pinning-and-cancellation.md)
- [07-mercenary-orders](07-mercenary-orders.md)
- [09-hired-evoker-and-vex](09-hired-evoker-and-vex.md), [09-hired-witch](09-hired-witch.md),
  [09-hired-ravager](09-hired-ravager.md) (so every contract type has an entity to spawn)

## Acceptance Criteria

- T-ARRIVE-1: `/aimmercs arrive`, owner watching the board → merc appears out of sight 24–40 blocks away, walks in, signs
  with happy particles, slot freed, Job Book shows it Active with 3d 0h.
- T-ARRIVE-2: with the board fully enclosed, the merc is placed at the board after 1200 ticks.
- T-ARRIVE-3: killing the merc en route marks the record DEAD with no refund.
- Cancelling an EN_ROUTE contract removes the walking merc and refunds escrow.
- Breaking the board with an EN_ROUTE merc removes it and drops escrow at the board.
- Without the debug command, a pinned contract arrives within 1–3 minutes while the board is loaded and not while it is
  unloaded.
- All five types arrive correctly (Ravager without a rider).

## Technical Background

- Visibility test from a position: `level.clip(new ClipContext(ownerEye, candidateEye, ClipContext.Block.VISUAL, ClipContext.Fluid.NONE, owner))`
  and treat a `MISS` (nothing hit) as visible.
- Surface finding: `level.getHeightmapPos(Heightmap.Types.MOTION_BLOCKING_NO_LEAVES, pos)`, then check the block below is
  sturdy, not fluid, and `level.noCollision(type.getSpawnAABB(x, y, z))` (important for the large Ravager box).
- Spawning: `type.create(level)`, `moveTo`, `finalizeSpawn(level, difficulty, MobSpawnType.EVENT, null)` — make sure the
  hired classes' `finalizeSpawn` doesn't add vanilla random equipment or banners/riders.
- Spawning into an unloaded chunk is impossible; only consider candidates where `level.isLoaded(pos)`.
- Navigation: `getNavigation().moveTo(x, y, z, speed)` re-issued periodically; `getNavigation().isDone()` to detect a
  stuck path.
