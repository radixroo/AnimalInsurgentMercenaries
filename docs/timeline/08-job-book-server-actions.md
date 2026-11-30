# Job Book Server Actions

**Task type:** Programming

Add the server side of every Job Book action except Dismiss: the C2S payloads, `ContractService` operations and full
server-side validation ([08 — UI](../08-ui.md#job-book-screen), [09 — Networking](../09-technical-architecture.md#networking),
[07 — Paying](../07-contracts-and-payment.md#paying-u11-u41-u43)). Dismiss is [09-dismissal](09-dismissal.md).

## Scope

- Payloads and handlers:
  - `PayContractC2S(contractId, n)` → `ContractService.pay`: owner, state ACTIVE/GRACE, `n ≥ 1`, player has `n × wage`
    (current config) in main inventory; remove it; `remainingTicks += n × termLength`; GRACE → ACTIVE if now > 0.
  - `SetOrderC2S(contractId, order)` → existing `ContractService.setOrder`; rejected in GRACE.
  - `CancelContractC2S` reused from [06-pinning-and-cancellation](06-pinning-and-cancellation.md) for the Posted tab.
  - `SetCompanyColorC2S(dyeId)` → store on `PlayerMercData`; push `companyColor` to all the owner's loaded mercs.
  - `BlacklistAddC2S(name)` → resolve via the server profile cache; errors "Unknown player" and "cannot blacklist
    yourself"; stored by UUID with last known name. `BlacklistRemoveC2S(uuid)`.
- Every handler replies with `ActionResultS2C` and triggers a fresh snapshot to the owner.
- Extend the temporary Job Book screen from [05-job-book-snapshot](05-job-book-snapshot.md) with minimal debug buttons, or
  test via a temporary command, so the actions can be exercised before the real UI exists.
- Lang keys for all error messages.

## Prerequisites

- [05-job-book-snapshot](05-job-book-snapshot.md)
- [06-pinning-and-cancellation](06-pinning-and-cancellation.md)
- [07-mercenary-orders](07-mercenary-orders.md)

## Acceptance Criteria

- T-BOOK-1: paying 3 terms takes 3 × wage and adds 9 days.
- T-BOOK-2: 10000 ticks into grace, paying 1 term leaves 62000 ticks (2d 14h) and the record is ACTIVE.
- Paying with insufficient currency fails with no change.
- T-BOOK-4: a remote Guard order on an unloaded merc is applied when it loads, at its last known position.
- Changing company color stores it and updates the synced `companyColor` on every loaded merc of that owner.
- Blacklisting an unknown name or yourself fails with the documented error; a known offline player can be added and
  removed.
- T-MP-5: forged Pay/SetOrder/Cancel payloads for another player's contract are rejected on a dedicated server.

## Technical Background

- Player name → UUID: `server.getProfileCache().get(name)` returns `Optional<GameProfile>` and only knows players who have
  joined (or been looked up) before, which matches P31.
- Use `long` arithmetic for `n × termLength` and clamp `n` so `n × wage` can't overflow an `int`.
- Handlers run on the main thread; `ctx.player()` is the authoritative sender — never accept an owner UUID from the client.
- Pushing to loaded mercs: find the entity by `record.entityId` via `server.getAllLevels()` → `level.getEntity(uuid)`;
  unloaded mercs read the new color from the record on load.
