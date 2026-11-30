# Contract Clock

**Task type:** Programming

Implement `ContractClock`, the server tick handler that advances paid time on ACTIVE and GRACE records and performs the
record-level state transitions ([07 — Term clock](../07-contracts-and-payment.md#term-clock-u39),
[07 — States from the clock](../07-contracts-and-payment.md#states-from-the-clock)). Entity-side effects (particles,
idle behavior, conversion) come in [08-grace-effects](08-grace-effects.md) and [10-desertion](10-desertion.md).

## Scope

- `ServerTickEvent.Post` handler that runs every 20 ticks and subtracts 20 from `remainingTicks` of every ACTIVE/GRACE
  record, loaded merc or not (P39).
- Skip records whose owner is offline when `contracts.termClockRequiresOwnerOnline` is true.
- Transitions through `ContractService`:
  - ACTIVE → GRACE when `remainingTicks ≤ 0`.
  - GRACE → DESERTED when `remainingTicks ≤ -termLength` (current config value). For now the record transition only;
    expose a `ContractService.desert(record)` operation with an entity hook that [10-desertion](10-desertion.md) fills.
- `/aimmercs tick <ticks>` debug command: advances every ACTIVE/GRACE clock by N (respecting the online-only flag) and
  applies the same transitions.
- Displayed-time helper: time left `max(remainingTicks, 0)` for ACTIVE; `remainingTicks + termLength` ("deserts in")
  for GRACE.

## Prerequisites

- [04-contract-service](04-contract-service.md)
- [05-debug-commands](05-debug-commands.md)
- [02-server-config](02-server-config.md)

## Acceptance Criteria

Record-level versions of T-CLOCK-1..4 (no merc entity yet; use record-only `/aimmercs spawn`):

- `/aimmercs time <c> 100`, wait 5 s → `list` shows GRACE.
- In grace, `/aimmercs tick 72000` → DESERTED, moved to history.
- With `termClockRequiresOwnerOnline=true` on a dedicated server, an offline owner's records do not advance while another
  player stays online; with `false` they do.
- Records keep their exact remaining time across a save/quit/reload.
- The clock costs no measurable tick time with 40 records for each of several players (e.g. under 0.1 ms per run).

## Technical Background

- `ServerTickEvent.Post` (NeoForge 21.x, game bus) fires once per server tick after the world ticks; use
  `event.getServer().getTickCount() % 20 == 0` to step every second.
- Online check: `server.getPlayerList().getPlayer(uuid) != null`.
- Iterate over a copy (or collect transitions then apply) to avoid concurrent modification when a record moves to history.
- The clock is intentionally independent of chunk loading and daylight cycle (`doDaylightCycle` false does not stop it).
