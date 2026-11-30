# 07 — Contracts and payment

## Contract record (server-side, in SavedData)
| Field | Type | Meaning |
|---|---|---|
| `id` | UUID | Contract id. |
| `owner` | UUID | Player who pinned it. |
| `type` | enum | PILLAGER, VINDICATOR, WITCH, EVOKER, RAVAGER. |
| `name` | string | Auto-name, e.g. "Vindicator #3" (P11). |
| `state` | enum | POSTED, EN_ROUTE, ACTIVE, GRACE, CANCELLED, DESERTED, DISMISSED, DEAD. |
| `boardId` / `boardPos` / `boardDim` | | Board it was pinned to. Kept for history display. |
| `escrow` | int | Currency held while POSTED/EN_ROUTE (= wage of one term at pin time). |
| `arrivalTicksLeft` | long | Countdown while POSTED. |
| `entityId` | UUID | Merc entity UUID once spawned. |
| `remainingTicks` | long | Paid time left. Can be negative (grace). Only meaningful in ACTIVE/GRACE. |
| `order`, `guardPos` | | Current order (see [06](06-mercenaries.md)). |
| `lastKnownPos`, `lastKnownDim` | | Updated every 100 ticks while the merc is loaded, and on unload. |
| `pendingAction` | enum | NONE, DESERT, DISMISS — applied when the merc next loads (P17). |
| `endedAtGameTime`, `endReason` | | For history: cause of death text, etc. |

## Wages and term (U17)
- **Term length:** 72000 ticks (3 Minecraft days), config `contracts.termLengthTicks`.
- **Wages per term:** Pillager 3, Vindicator 4, Witch 5, Evoker 8, Ravager 12 (config). Paid in `#aimmercs:merc_currency`.
- The wage charged is the config value **at the moment of payment** (a config change affects future payments only).

## Pinning (U11, U24, U26)
Owner, at the Board screen, puts a contract item in an empty slot and confirms. Server checks, in order:
1. Player is the board's owner.
2. Slot is empty; board has < 6 POSTED/EN_ROUTE contracts.
3. Player's active + posted count (states POSTED, EN_ROUTE, ACTIVE, GRACE, across all boards) < 40.
4. Player has ≥ wage of currency in main inventory (P16).
On success: one contract item consumed, wage removed from inventory into `escrow`, record created in POSTED with
`arrivalTicksLeft` = random in [1200, 3600] (P7). On failure: nothing consumed; the screen shows the reason.

## Arrival (U16, P7)
- `arrivalTicksLeft` counts down **only while the board's chunk is loaded** (ticked by the board block entity).
- At 0: pick a spawn point 24–40 blocks from the board (random horizontal direction), on a valid surface, **not visible**
  from the owner (no line of sight from the owner's eyes if the owner is in the same dimension within 64 blocks).
  Try up to 20 candidates per tick for up to 100 ticks; if none is found, spawn at the farthest valid spot found, or at
  the board if none.
- The merc spawns (state EN_ROUTE, `entityId` set) with stock equipment (Pillager: crossbow; Vindicator: iron axe;
  others: none) and walks to the board, ignoring combat unless attacked.
- **Signing:** when within 3 blocks of the board, or 1200 ticks after spawning (path timeout → teleported next to the
  board), the merc signs: `escrow` is consumed (set to 0), `remainingTicks = termLength`, state ACTIVE, order IDLE,
  board slot cleared, `HAPPY_VILLAGER` particles.
- If the merc's chunk unloads while EN_ROUTE, it continues when loaded again; the 1200-tick timeout only counts while loaded.
- Killed while EN_ROUTE → DEAD, escrow consumed, no refund [P23].

## Term clock (U39)
- A server tick handler iterates ACTIVE and GRACE records once per **20 ticks** and subtracts 20 from `remainingTicks`
  (works whether or not the merc's chunk is loaded).
- If `contracts.termClockRequiresOwnerOnline = true`, records whose owner is offline are skipped.
- The clock never runs for POSTED/EN_ROUTE records.
- Displayed time left = `max(remainingTicks, 0)`; in GRACE the book shows the time left before desertion
  (`remainingTicks + termLength`).

## States from the clock
| Condition | State |
|---|---|
| `remainingTicks > 0` | ACTIVE |
| `-termLength < remainingTicks ≤ 0` | GRACE (one full term, U40) |
| `remainingTicks ≤ -termLength` | → DESERTED |

Note: if the term length config changes, the grace window uses the current term length.

## Paying (U11, U41, U43)
- Job Book action "Pay N terms" (N ≥ 1, no upper cap). Server checks ownership and that the player has
  N × wage in main inventory; removes it; `remainingTicks += N × termLength`.
- Because the clock is continuous, paying during GRACE first covers the overdue time (back pay). Example: 10000 ticks
  into grace (`remainingTicks = -10000`), paying 1 term leaves `62000` → ACTIVE with 62000 ticks.
- Paying is possible in ACTIVE and GRACE only.
- On GRACE → ACTIVE: `unpaid` cleared, stored order resumes, particles stop.

## Grace (U40, U41)
On entering GRACE: merc set `unpaid = true`, behaves IDLE, refuses orders, emits angry particles. It still defends
itself, can still be equipped, paid, or dismissed.

## Desertion (U42, P17)
When `remainingTicks ≤ -termLength`:
- If the merc is loaded: convert it to the vanilla type (`HiredPillager` → `minecraft:pillager`, etc.) keeping position,
  rotation, health, and main-hand item; the new mob has default vanilla AI (hostile to all players and villagers),
  is **not** persistent (can despawn like any wild mob), main-hand drop chance 0 so the player-given weapon is lost.
  A HiredRavager becomes `minecraft:ravager`.
- If unloaded: `pendingAction = DESERT`; conversion happens when the merc entity next loads.
- Record → DESERTED, moved to history with last known position.

## Dismissal (U45, U46, U51)
- Job Book "Dismiss" (confirmation dialog). Allowed in ACTIVE and GRACE.
- Record → DISMISSED immediately (stops counting toward the limit, clock stops, no refund).
- Loaded merc: stops fighting, walks directly away from the owner (or from its position if the owner is elsewhere) for
  up to 200 ticks, then despawns with `POOF` particles. It is not invulnerable; if killed while leaving, the
  record stays DISMISSED. While leaving it defends itself but never attacks its former owner. Its weapon is lost.
- Unloaded merc: `pendingAction = DISMISS`; removed silently when it next loads.

## Cancellation (U45)
- Board screen or Job Book "Cancel" on a POSTED or EN_ROUTE contract (owner only).
- Escrow is returned to the owner's inventory (dropped at their feet if full); the contract item is **not** returned.
- EN_ROUTE: the walking merc is removed silently [P24].
- Board broken: same, except escrow is dropped as items at the board position (P2).

## Death (U44)
- `LivingDeathEvent` on a merc: record → DEAD with cause (death message text) and position. No drops, no XP, no refund.
- Frees a slot toward the 40 limit immediately.

## Orphan safety
- A merc entity whose `contractId` has no record, or whose record is in an ended state, is discarded on load
  (protects against stale entities, e.g. after a dismissed merc's chunk is restored from backup).
- A record in ACTIVE/GRACE whose entity can't be found is **not** auto-ended (it may simply be unloaded).
  The Job Book shows "Location unknown" if it has no last known position.
