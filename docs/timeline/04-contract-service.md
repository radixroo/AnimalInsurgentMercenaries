# Contract Service

**Task type:** Programming

Create `contract/ContractService`, the single entry point for every mutation of contract data
([09 — Technical architecture](../09-technical-architecture.md#data-storage)). This task builds the skeleton and the
shared primitives; feature tasks add their operations (pin, pay, cancel, dismiss, order, desert) to it.

## Scope

- Service obtained from the server (static methods taking `MinecraftServer`, or an instance cached per server).
- Primitives every later operation uses:
  - `createRecord(owner, type, board)` — assigns id and auto-name ("Vindicator #N", per-owner per-type counter, never
    reused, P11) and stores it.
  - `transition(record, newState, reason)` — validates the transition against the state machine in
    [03 — Gameplay flow](../03-gameplay-flow.md#contract-state-machine), sets `endedAtGameTime`/`endReason` for ended
    states, triggers history trimming, marks data dirty.
  - `liveCount(owner)` (POSTED, EN_ROUTE, ACTIVE, GRACE across all boards) and `canHireMore(owner)` against
    `contracts.maxMercsPerPlayer`.
  - Currency helpers: count items in `#aimmercs:merc_currency` in the player's **main inventory** (P16), remove N, and
    give/drop N of the tag's first entry.
  - A change-listener hook (e.g. `onRecordChanged(record)`) that later tasks use to push updates to loaded merc entities
    and open screens.
- Board lookups for contract operations (e.g. resolve a record's `boardId` to its `BoardEntry`) via the board registry
  in `MercenaryData` (registration itself is done by the board block).

Not covered: concrete gameplay operations (each feature task adds its own), the clock ([06-contract-clock](06-contract-clock.md)).

## Prerequisites

- [03-mercenary-saved-data](03-mercenary-saved-data.md)

## Acceptance Criteria

- Illegal transitions (e.g. DEAD → ACTIVE, POSTED → GRACE) are rejected and logged; legal ones succeed.
- Auto-names increment per owner per type and are not reused after a record ends.
- Currency helpers only count/take from the 36 main inventory slots (not armor, offhand, ender chest) and accept any item
  in the currency tag 1:1.
- Refunds go to the inventory and drop at the player's feet when full.
- No code outside `ContractService` mutates contract records or player data (enforced by review); the board registry
  methods in `MercenaryData` are the only other writers.

## Technical Background

- `player.getInventory().items` is the 36-slot main inventory (hotbar + storage); `armor` and `offhand` are separate lists.
- Tag iteration for "first entry": `BuiltInRegistries.ITEM.getTag(ModTags.MERC_CURRENCY)` returns the `HolderSet.Named`
  in JSON order; fall back to `minecraft:emerald` if the tag is empty.
- Giving items: `player.getInventory().add(stack)` returns false/leaves a remainder when full; then
  `player.drop(stack, false)`. Split large amounts into stacks of `getMaxStackSize()`.
- Server-side game time for timestamps: `server.overworld().getGameTime()`.
- All service calls must happen on the server main thread (payload handlers and tick events already are).
