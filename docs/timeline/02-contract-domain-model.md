# Contract Domain Model

**Task type:** Programming

Define the core enums and the `ContractRecord` data type with serialization, as specified in
[07 — Contracts & payment](../07-contracts-and-payment.md#contract-record-server-side-in-saveddata). These are pure data
types used by storage, services, entities and networking.

## Scope

- Enums in `contract/`:
  - `MercType`: PILLAGER, VINDICATOR, WITCH, EVOKER, RAVAGER.
  - `ContractState`: POSTED, EN_ROUTE, ACTIVE, GRACE, CANCELLED, DESERTED, DISMISSED, DEAD, with helpers such as
    `isLive()` (counts toward the limit), `isOnBoard()` (POSTED/EN_ROUTE), `isEnded()`.
  - `MercOrder`: IDLE, FOLLOW, GUARD, STAY (with a `next()` for in-person cycling).
  - `PendingAction`: NONE, DESERT, DISMISS.
- `ContractRecord` with every field of doc 07: `id`, `owner`, `type`, `name`, `state`, `boardId`/`boardPos`/`boardDim`,
  `escrow`, `arrivalTicksLeft`, `entityId`, `remainingTicks`, `order`, `guardPos`, `lastKnownPos`/`lastKnownDim`,
  `pendingAction`, `endedAtGameTime`, `endReason`.
- A `Codec` for `ContractRecord` (and the enums) suitable for NBT persistence; optional fields use optional codec fields.
- `endReason` represented so it can carry a death message (see Technical Background).

Not covered: where records are stored ([03-mercenary-saved-data](03-mercenary-saved-data.md)), any mutation rules
([04-contract-service](04-contract-service.md)), network codecs (added with the payloads that need them).

## Prerequisites

- [01-project-setup](01-project-setup.md)

## Acceptance Criteria

- A record with every field populated encodes to NBT and decodes back to an equal record (round trip), including
  null/absent optional fields (`entityId`, `guardPos`, `lastKnownPos`, `endReason`).
- Enum values serialize by stable lowercase names, not ordinals, so reordering enums later can't corrupt saves.
- The state helper methods match the table in [03 — Gameplay flow](../03-gameplay-flow.md#contract-state-machine).

## Technical Background

- Mojang's DataFixerUpper `Codec`s: `RecordCodecBuilder.create(i -> i.group(...).apply(i, ContractRecord::new))`.
  `optionalFieldOf` for nullable fields (wrap in `Optional`).
- Useful vanilla codecs: `UUIDUtil.CODEC`, `BlockPos.CODEC`, `Level.RESOURCE_KEY_CODEC` (dimension keys),
  `StringRepresentable.fromEnum(...)` for enums implementing `StringRepresentable`.
- `RecordCodecBuilder.group` takes at most 16 fields; group nested values (e.g. a board reference sub-record, a
  last-known-location sub-record) to stay under the limit.
- Encode/decode against NBT with `NbtOps.INSTANCE` (`codec.encodeStart(NbtOps.INSTANCE, value)` /
  `codec.parse(NbtOps.INSTANCE, tag)`).
- Death messages are `Component`s. `ComponentSerialization.CODEC` needs registry access (use
  `RegistryOps.create(NbtOps.INSTANCE, registries)` when encoding) — or store the already-resolved plain string; pick one
  and document it on the field.
