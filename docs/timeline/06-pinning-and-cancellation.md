# Pinning and Cancellation

**Task type:** Programming

Wire the Board screen's Pin and Cancel buttons to validated server operations, take the first wage into escrow, and
cancel posted contracts when a board is broken ([07 — Pinning](../07-contracts-and-payment.md#pinning-u11-u24-u26),
[07 — Cancellation](../07-contracts-and-payment.md#cancellation-u45), P2).

## Scope

- `PinContractC2S` (or the vanilla menu button mechanism) from the Board screen.
- `ContractService.pin(player, board, contractStack)` validating in order: board owner, free slot (< `boardSlots`),
  live count < `maxMercsPerPlayer`, currency ≥ wage in main inventory. On success: consume one contract item from the
  input slot, move the wage into `escrow`, create a POSTED record with `arrivalTicksLeft` random in
  [`delayMinTicks`, `delayMaxTicks`], put its id in the board slot. On failure: nothing consumed, `ActionResultS2C` with
  the reason (not owner, board full, merc limit reached, not enough currency).
- `CancelContractC2S` + `ContractService.cancel(player, contractId)`: owner only, POSTED or EN_ROUTE; escrow returned to
  inventory (dropped at feet if full); contract item not returned; record → CANCELLED; slot cleared. Entity removal for
  EN_ROUTE is added in [10-mercenary-arrival](10-mercenary-arrival.md) via a hook.
- Board broken: every POSTED/EN_ROUTE record on it → CANCELLED, escrow dropped as item entities at the board position
  (first entry of the currency tag), same EN_ROUTE hook.
- Enable Pin/Cancel in the Board screen for the owner; refresh the slot list and merc count after every change.
- Lang keys for all error messages.

## Prerequisites

- [05-board-menu-and-screen](05-board-menu-and-screen.md)
- [04-contract-service](04-contract-service.md)
- [04-item-tags-and-models](04-item-tags-and-models.md) (currency and contracts tags)

## Acceptance Criteria

- T-PIN-1: pinning a Vindicator Contract with ≥ 4 emeralds consumes the contract and 4 emeralds; the slot shows Posted.
- T-PIN-2: pinning with 3 emeralds is refused; nothing consumed; "Not enough emeralds" shown.
- T-PIN-3: at 40 live contracts (create extras with `/aimmercs spawn`), pinning is refused with "limit reached".
- T-PIN-4: cancelling a posted contract returns 4 emeralds; the contract item is not returned.
- A seventh pin on a full board is refused.
- T-BOARD-4: breaking a board with two posted contracts drops their escrow at the board and marks both CANCELLED.
- A forged `PinContractC2S`/`CancelContractC2S` from a non-owner (or for another player's contract) is rejected.

## Technical Background

- Two ways to send a menu button press: a custom C2S payload carrying the container id, or the vanilla
  `AbstractContainerMenu#clickMenuButton(Player, int id)` triggered client-side with
  `Minecraft.getInstance().gameMode.handleInventoryButtonClick(containerId, id)`. The vanilla path needs no new payload
  and already checks the player has that menu open.
- The server must read the contract from the **menu's** input slot, never trust an item sent by the client.
- Dropping items at a position: `Containers.dropItemStack(level, x, y, z, stack)` or `new ItemEntity(...)` +
  `addFreshEntity`.
- Random range: `level.getRandom().nextIntBetweenInclusive(min, max)`.
