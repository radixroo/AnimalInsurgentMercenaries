# Mercenary Board Block

**Task type:** Programming

Register the Mercenary Board block, its block item and its block entity, including ownership, the board registry entry
and the ticking hook later tasks use ([04 — Items, blocks, tags](../04-items-blocks-tags.md#mercenary-board-block--block-entity)).

## Scope

- `MercenaryBoardBlock`: horizontal `FACING` (placed facing the player), wood-like properties (axe, hardness 2.5, wood
  sound, flammable like planks, P27), `noOcclusion`, drops itself (via loot table in
  [05-mercenary-board-data-files](05-mercenary-board-data-files.md)).
- `MercenaryBoardBlockEntity` saving `owner`, `boardId`, `slots[boardSlots]`, `brokerUuid`, `brokerRespawnAtGameTime`.
- Placement by a player sets `owner` and a new `boardId` and registers the board in the board registry. Placement by a
  non-player leaves `owner` empty; such a board is inert (P26).
- Removal (any cause: player, explosion, piston-free replacement, `/setblock`) unregisters it and calls a
  `onBoardRemoved` hook that later tasks extend (cancelling posted contracts, Broker leaving).
- Server-side block entity ticker that later tasks extend (Broker spawning, arrival timers).
- Block item registered and added to the creative tab; lang entry.
- Right-click: placeholder no-op returning success (screen comes in [05-board-menu-and-screen](05-board-menu-and-screen.md)).

Not covered: recipe, blockstate/model JSON and loot table ([05-mercenary-board-data-files](05-mercenary-board-data-files.md)).

## Prerequisites

- [02-registry-scaffolding](02-registry-scaffolding.md)
- [03-mercenary-saved-data](03-mercenary-saved-data.md) (board registry register/unregister)

## Acceptance Criteria

- A player-placed board stores the placer's UUID and appears in the board registry; data survives save/reload.
- A board placed by a dispenser or `/setblock` has no owner and is not in the registry.
- Breaking the board by hand, by TNT and by `/setblock air` all unregister it.
- The board can be broken faster with an axe and burns like planks.
- The ticker runs only on the server.

## Technical Background

- 1.20.5+ blocks with block entities extend `BaseEntityBlock` and must implement `codec()` (e.g.
  `simpleCodec(MercenaryBoardBlock::new)`); also override `getRenderShape` to `RenderShape.MODEL` (the default for
  `BaseEntityBlock` is invisible).
- Facing: `HorizontalDirectionalBlock.FACING`, add in `createBlockStateDefinition`, set in `getStateForPlacement` from
  `context.getHorizontalDirection().getOpposite()`.
- Owner: `setPlacedBy(Level, BlockPos, BlockState, LivingEntity placer, ItemStack)` — only fires for living placers, so a
  dispenser placement naturally leaves the owner unset.
- Removal for **all** causes: override `onRemove(BlockState, Level, BlockPos, BlockState newState, boolean)` and act when
  `!state.is(newState.getBlock())`, before calling super (which removes the block entity). `playerWillDestroy` alone
  misses explosions.
- Flammability: NeoForge `IBlockExtension#getFlammability` / `getFireSpreadSpeed` / `isFlammable` overrides (values 5/20
  like planks) avoid touching `FireBlock`'s private registry.
- Block entity type: `BlockEntityType.Builder.of(MercenaryBoardBlockEntity::new, BOARD.get()).build(null)`.
  Persist with `saveAdditional(CompoundTag, HolderLookup.Provider)` / `loadAdditional(...)`; call `setChanged()` after
  changes.
- Ticker: `getTicker` returning `createTickerHelper(type, ModBlockEntities.BOARD.get(), MercenaryBoardBlockEntity::serverTick)`
  only when `!level.isClientSide`. Block entities only tick while their chunk is loaded and ticking — this is what makes
  the arrival timer "only while the board's chunk is loaded".
