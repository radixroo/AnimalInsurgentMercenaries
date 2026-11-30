# Board Menu and Screen

**Task type:** Programming

Implement the Board container menu and screen in display form: owner and read-only views, contract input slot, slot list
and merc count ([08 — UI, Board screen](../08-ui.md#board-screen)). The Pin and Cancel actions are wired in
[06-pinning-and-cancellation](06-pinning-and-cancellation.md).

## Scope

- `menu/BoardMenu extends AbstractContainerMenu` registered in `ModMenus`; opened by right-clicking a board.
- Owner view: one input slot accepting only `#aimmercs:contracts`, player inventory + hotbar, shift-click support, input
  item returned to the player when the menu closes.
- Non-owner view: same menu without the input slot; no Pin/Cancel controls; "Owner: <name>" shown.
- Board state sent to the client (owner name, six slot rows with name and state "Posted — arriving soon" / "En route",
  merc count `live / max`), refreshed while the screen is open.
- `client/BoardScreen`: layout per doc 08 using the background texture if present, otherwise a plain vanilla-style panel;
  shows the wage of the contract in the input slot; a reserved error line that displays `ActionResultS2C` messages.
- Pin and Cancel buttons drawn but disabled (enabled by the next task).
- Inert (ownerless) boards open the read-only view with "Owner: none".
- Lang keys for all labels.

## Prerequisites

- [04-mercenary-board-block](04-mercenary-board-block.md)
- [04-item-tags-and-models](04-item-tags-and-models.md) (contracts tag)
- [02-network-payload-infrastructure](02-network-payload-infrastructure.md)
- [04-contract-service](04-contract-service.md)
- [01-screen-background-textures](01-screen-background-textures.md) (optional; falls back to plain panel)

## Acceptance Criteria

- Owner right-click opens the screen with input slot and inventory; only contract items can be placed in the slot.
- Closing the screen with a contract in the slot returns it to the inventory (or drops it if full).
- T-BOARD-3: a non-owner sees the read-only screen with no input slot.
- The header shows "Merc count: N / 40" using the live count from `ContractService`.
- Placing a contract in the slot shows its current wage.
- Opening on a dedicated server with two clients works (no client-class loading on the server).

## Technical Background

- Menus with extra open data: register with `IMenuTypeExtension.create((id, inv, buf) -> new BoardMenu(id, inv, buf))`
  and open with `serverPlayer.openMenu(menuProvider, buf -> buf.writeBlockPos(pos).writeBoolean(isOwner)...)`.
- Screen registration: `RegisterMenuScreensEvent` (mod bus, client) → `event.register(ModMenus.BOARD.get(), BoardScreen::new)`.
- Slot filtering: subclass `Slot` and override `mayPlace(ItemStack)` to check `stack.is(ModTags.CONTRACTS)`.
- `quickMoveStack` must be implemented for shift-click; `stillValid` should check distance to the board and that the
  block still exists (`AbstractContainerMenu.stillValid(ContainerLevelAccess, player, block)`).
- Returning the input item: override `removed(Player)` and use `clearContainer(player, container)`.
- Slot row data can be synced via a dedicated S2C payload sent on open and after changes (preferred over `ContainerData`,
  which only carries shorts/ints).
- Block interaction: override `useWithoutItem(BlockState, Level, BlockPos, Player, BlockHitResult)` (1.20.5+) and return
  `InteractionResult.sidedSuccess(level.isClientSide)`.
