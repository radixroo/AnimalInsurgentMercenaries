# Mercenary Saved Data

**Task type:** Programming

Implement the world-global persistent store: `MercenaryData` (SavedData on the overworld) holding per-player
`PlayerMercData` and the board registry ([09 — Technical architecture](../09-technical-architecture.md#data-storage)).

## Scope

- `PlayerMercData`: list of `ContractRecord`s (live + history), `DyeColor companyColor` (default RED, P29),
  `Set<UUID> blacklist`, `int brokerXp`, `Map<MercType, Integer> nameCounters` (never decremented, P11).
- `BoardEntry` (boardId → owner UUID, dimension, pos) and the board registry map, with `registerBoard` /
  `unregisterBoard` / `getBoard` methods that mark the data dirty (the board registry is the one store the board block
  writes directly; contract records still go through `ContractService`).
- `MercenaryData extends SavedData` with `Map<UUID, PlayerMercData> players` and `Map<UUID, BoardEntry> boards`, codecs for
  everything, and a static `get(MinecraftServer)` accessor that always uses the overworld's data storage.
- History trimming: when a record ends, keep at most `contracts.historySize` ended records per player (oldest dropped).
- Read helpers: records by owner, record by contract id (index map rebuilt on load), live count per player.

Not covered: the rules for creating/changing records ([04-contract-service](04-contract-service.md)); every mutation
must later go through that service, which marks the data dirty.

## Prerequisites

- [02-contract-domain-model](02-contract-domain-model.md)
- [02-server-config](02-server-config.md)

## Acceptance Criteria

- Data written in one session (e.g. via a temporary test hook) is present after a full save, quit and reload of the world.
- `<world>/data/aimmercs.dat` (or the chosen name) exists after saving and is absent from other dimensions' data folders.
- Data is accessible on a dedicated server while the owning player is offline.
- History never exceeds `historySize` ended records per player; live records are never trimmed.

## Technical Background

- 1.21.1 SavedData: `new SavedData.Factory<>(MercenaryData::new, MercenaryData::load, null)` where `load` is
  `(CompoundTag, HolderLookup.Provider) -> MercenaryData`; override `save(CompoundTag, HolderLookup.Provider)`.
  Obtain with `server.overworld().getDataStorage().computeIfAbsent(factory, "aimmercs")`.
- `setDirty()` must be called after any change or the data won't be written. Saving happens on world save/autosave.
- Storing on the overworld makes it global across dimensions; the overworld is always loaded while the server runs.
- Player attachments (`AttachmentType`) are **not** used because they are only available while the player is online,
  and the clock / desertion / board logic must run with the owner offline (U39).
- `DyeColor.CODEC`, `UUIDUtil.CODEC`, `Codec.unboundedMap(...)` (map keys must be string-codecs, e.g. UUID as string via
  `UUIDUtil.STRING_CODEC`), `Codec.list(...)`.
