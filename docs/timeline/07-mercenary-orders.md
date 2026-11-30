# Mercenary Orders

**Task type:** Programming

Implement the four orders — IDLE, FOLLOW, GUARD, STAY — as movement behavior, in-person order cycling, and order storage
on the record so remote changes apply when the merc loads ([06 — Orders](../06-mercenaries.md#orders-u27-u28-u30-u31)).
Which targets each order engages is [08-mercenary-targeting](08-mercenary-targeting.md).

## Scope

- Movement goals in `entity/merc/goal/`, gated on the effective order:
  - IDLE: random stroll within ~16 blocks of the point where it became Idle (P36).
  - FOLLOW: follow the owner like a tamed wolf, stop within ~4 blocks, teleport next to the owner when farther than
    `behavior.followTeleportDistance` in the same dimension (P13). Owner offline or in another dimension → behave like STAY
    while keeping the FOLLOW order (U38).
  - GUARD: patrol randomly within `behavior.guardRadius` of `guardPos`; return when farther than radius + 8.
  - STAY: no movement (knockback still applies).
- **Effective order** helper in `MercCommon`: returns IDLE while `unpaid`, else the stored order (the grace behavior
  itself is [08-grace-effects](08-grace-effects.md); this task just exposes the hook).
- In-person control: owner shift-right-click with an empty main hand cycles IDLE → FOLLOW → GUARD → STAY → IDLE; GUARD
  sets `guardPos` to the merc's position; merc plays its ambient sound. Non-owners: nothing.
- `ContractService.setOrder(owner, contractId, order)`: stores order (and `guardPos` = current position if loaded,
  else `lastKnownPos`) on the record and pushes it to the loaded entity; unloaded mercs pick it up on load.
- New mercs start IDLE.

## Prerequisites

- [06-mercenary-framework](06-mercenary-framework.md)

## Acceptance Criteria

- T-ORDER-1: shift-right-click with an empty hand cycles Idle → Follow → Guard → Stay → Idle (verify via `/aimmercs list`
  or a temporary name display).
- T-ORDER-2: in Follow, running 30 blocks away makes the merc teleport to the owner.
- T-ORDER-3: in Follow, entering the Nether leaves the merc in place; returning resumes following.
- Guard: the merc wanders within 12 blocks of the guard point and walks back when led away.
- Stay: the merc does not move.
- A non-owner shift-right-clicking does nothing.
- Calling `setOrder` (temporarily via a debug hook or the `ContractService` from a command) on an unloaded merc applies
  the order once its chunk loads (T-BOOK-4 is re-verified via the UI later).

## Technical Background

- Vanilla `FollowOwnerGoal` requires `TamableAnimal`, so write an equivalent; its teleport logic
  (`TamableAnimal#tryToTeleportToOwner`, `canTeleportTo`) is a good reference for safe landing spots.
- Owner lookup: `((ServerLevel) level).getServer().getPlayerList().getPlayer(ownerId)`, then compare
  `owner.level() == this.level()`.
- Guard: `restrictTo(guardPos, radius)` + `MoveTowardsRestrictionGoal` + `WaterAvoidingRandomStrollGoal` (which respects
  the restriction) is the simplest vanilla-based patrol.
- Movement goals use `Goal.Flag.MOVE`; give order goals priorities that don't starve the vanilla attack goals but let
  arrival/dismissal goals (later tasks, V13) take precedence.
- `mobInteract(Player, InteractionHand)` is the entity right-click hook; `player.isShiftKeyDown()` and
  `player.getItemInHand(hand).isEmpty()`. Return `InteractionResult.sidedSuccess(level().isClientSide)` when handled.
- `playAmbientSound()` plays the type's ambient sound.
