# Broker Spawning and Lifecycle

**Task type:** Programming

Bind Brokers to boards: first spawn after placement, respawn after death, the duplicate/stale guard, and leaving when the
board is gone ([05 — Spawning and lifecycle](../05-broker.md#spawning-and-lifecycle)).

## Scope

- Board ticker: if the board has an owner and no Broker (no UUID and no pending respawn), schedule the first spawn
  `broker.firstSpawnDelayTicks` after placement (P6).
- Spawn on a valid standing spot 2–8 blocks from the board (solid below, two free blocks above); retry every 100 ticks if
  none is found. Store the new Broker's UUID on the board; give the Broker the board's pos and id.
- Broker death (`LivingDeathEvent`): find its board via the board registry and set
  `brokerRespawnAtGameTime = now + broker.respawnDelayTicks`. When that time has passed and the board ticks, spawn a new
  one. If the board was unloaded, spawn on its next tick.
- Duplicate guard: if the stored Broker UUID belongs to a living Broker, do nothing. If the entity can't be found after
  the board has been loaded for 200 ticks, treat it as dead and schedule a respawn.
- Broker leaving: every 100 ticks the Broker checks its board still exists (block entity present with the same
  `boardId`); if not, it despawns with `POOF` particles. Board removal also makes its loaded Broker leave immediately
  (extend the board's `onBoardRemoved` hook).
- Ownerless (inert) boards never spawn a Broker.

Not covered: trading ([06-broker-trading](06-broker-trading.md)).

## Prerequisites

- [03-broker-entity](03-broker-entity.md)
- [04-mercenary-board-block](04-mercenary-board-block.md)

## Acceptance Criteria

- T-BOARD-2: placing a board makes a Broker appear within ~5 s; it stays within 16 blocks.
- Killing the Broker and running `/time add 24000` (with the board loaded) spawns a new Broker; only one Broker exists
  per board at any time.
- Breaking the board makes its Broker poof immediately.
- Leaving the area (unloading the board's chunk) and returning does not create a second Broker.
- Using `/kill` on the Broker while its board is unloaded, then returning after the respawn delay, produces exactly one
  new Broker.
- A board placed via `/setblock` never gets a Broker.

## Technical Background

- Find an entity by UUID: `serverLevel.getEntity(uuid)` returns null when the entity is unloaded **or** gone, which is
  why the stale check waits 200 ticks after load before concluding the Broker is missing.
- Clocks: `level.getGameTime()` is monotonic and is what doc 05 names (`brokerRespawnAtGameTime`), but `/time add`
  only advances `level.getDayTime()`. T-BROKER-4 uses `/time add 24000`, so either drive the respawn from day
  time, or keep game time and add a debug way to skip it — decide, and flag the choice to the project owner so docs 05/13
  stay consistent.
- Valid spot: check `level.getBlockState(below).isFaceSturdy(level, below, Direction.UP)` and
  `level.noCollision(type.getSpawnAABB(x, y, z))`.
- Spawning: `EntityType#create(level)`, `moveTo(...)`, `finalizeSpawn(...)` with `MobSpawnType.EVENT`, then
  `level.addFreshEntity(entity)`.
- Poof: `serverLevel.sendParticles(ParticleTypes.POOF, x, y, z, count, dx, dy, dz, speed)` then `entity.discard()`.
- `LivingDeathEvent` is on the game bus and fires server-side before removal.
