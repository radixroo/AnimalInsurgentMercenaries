# Dismissal

**Task type:** Programming

Let owners dismiss a merc: the contract ends immediately and the merc walks away peacefully and vanishes, or is removed on
next load if unloaded ([07 — Dismissal](../07-contracts-and-payment.md#dismissal-u45-u46-u51), P37, V13).

## Scope

- `DismissContractC2S(contractId)` + `ContractService.dismiss`: owner only, ACTIVE or GRACE; record → DISMISSED
  immediately (leaves the limit, clock stops, no refund).
- Loaded merc: enters a "leaving" mode with a top-priority goal — stop fighting (except self-defense, never against the
  former owner), walk directly away from the owner (or from its own position if the owner is elsewhere) for up to 200
  ticks, then `POOF` particles and discard. Not invulnerable; if killed while leaving the record stays DISMISSED.
  The leaving state is saved so a reload mid-walk continues/finishes it.
- Unloaded merc: `pendingAction = DISMISS`; removed silently on next load (orphan handling already discards ended
  records — make sure the pending action path is explicit and tested).
- The merc's weapon is lost.
- Temporary debug button/command for testing until [10-job-book-screen](10-job-book-screen.md) adds the real button.

## Prerequisites

- [08-job-book-server-actions](08-job-book-server-actions.md)
- [08-mercenary-targeting](08-mercenary-targeting.md)

## Acceptance Criteria

- T-LIFE-1: dismissing an active merc makes it walk away and poof; weapon gone; record DISMISSED in history.
- T-LIFE-2: dismissing during grace works the same.
- T-LIFE-4: restoring a backup chunk containing a dismissed merc discards it on load.
- A leaving merc hit by a zombie fights back; hit by the former owner, it does not.
- Dismissing an unloaded merc removes it silently when its chunk loads.
- A forged dismiss for another player's contract is rejected.

## Technical Background

- Walk-away target: `DefaultRandomPos.getPosAway(mob, 16, 7, ownerPos)` (or `LandRandomPos.getPosAway`) gives a reachable
  point away from a position; re-pick when reached.
- Interrupting other goals (V13): give the leave goal the highest priority with `MOVE` and `LOOK` flags, clear the target
  (`setTarget(null)`), and make the merc's order/target goals return false from `canUse()` while leaving.
- Entities are saved with their goals reset; persist a `leaving` flag + remaining ticks in `addAdditionalSaveData`.
- `serverLevel.sendParticles(ParticleTypes.POOF, ...)` then `discard()` (no death event, no drops).
