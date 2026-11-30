# Job Book Snapshot

**Task type:** Programming

Make the Job Book open: the server builds a snapshot of the player's data and sends it, and the client opens a minimal
Job Book screen that lists it ([08 — UI, Job Book](../08-ui.md#job-book-screen), [09 — Networking](../09-technical-architecture.md#networking)).
The full tabbed UI is [10-job-book-screen](10-job-book-screen.md).

## Scope

- `JobBookSnapshotS2C` (the doc's `OpenJobBookS2C` / `JobBookSnapshotS2C` may be one payload with an "open" flag):
  live records (ACTIVE/GRACE with name, type, state, time left, order, last known location, main-hand item), posted
  records grouped by board (POSTED/EN_ROUTE with escrow), settings (company color, blacklist as UUID + last known name),
  history (last `historySize`), live count, limit, wages per type, term length.
- Server builder that assembles the snapshot from `MercenaryData`.
- `JobBookItem` use → server sends the snapshot with "open" set → client opens a placeholder `JobBookScreen` that dumps
  the data as plain text lists (enough to verify contents).
- "Push on change": register a `ContractService` change listener that re-sends the snapshot to the owner if their Job
  Book screen is open (server tracks which players have it open; client sends a close notification or the server
  simply sends and the client ignores it when closed — choose one).

## Prerequisites

- [02-network-payload-infrastructure](02-network-payload-infrastructure.md)
- [04-contract-service](04-contract-service.md)
- [03-job-book-and-contract-items](03-job-book-and-contract-items.md)

## Acceptance Criteria

- Using the Job Book opens a screen listing the records created with `/aimmercs spawn` (record-only) and their time left.
- Changing a record with `/aimmercs time` while the book is open updates the displayed value without reopening.
- T-BOOK-5: discarding the Job Book and using a different Job Book shows the same data (nothing is stored on the item).
- A player only ever receives their own data.
- Works on a dedicated server.

## Technical Background

- Snapshot payloads can be large; `StreamCodec` lists (`ByteBufCodecs.collection(ArrayList::new, ...)`) are fine for
  ≤ 40 live + 200 history entries. Item stacks for weapon icons use `ItemStack.OPTIONAL_STREAM_CODEC` (requires
  `RegistryFriendlyByteBuf`).
- Opening a non-container screen from a packet: on the client handler call `Minecraft.getInstance().setScreen(new JobBookScreen(...))`
  inside client-only code.
- Time formatting: 1 Minecraft day = 24000 ticks, 1 Minecraft hour = 1000 ticks → `Xd Yh`.
- The client clock may drift between snapshots; showing the server value as of the last snapshot is acceptable
  (snapshots are pushed on every change; optionally re-request every few seconds while open).
