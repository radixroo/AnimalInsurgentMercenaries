# 03 — Gameplay flow

## Player journey

1. **Craft and place a Mercenary Board** (recipe in [04](04-items-blocks-tags.md)). The placer becomes its owner.
2. **The Broker appears** near the board shortly after placement and wanders within 16 blocks of it ([05](05-broker.md)).
3. **Trade with the Broker** (owner only). At Novice level it sells the Job Book (5 em) and the Pillager Contract (2 em).
   Buying raises the player's broker level, unlocking Vindicator, Witch, Evoker and Ravager contracts.
4. **Pin a contract**: open the board, put a contract item in the input slot, press Pin (a board holds 6 posted contracts). The first term's wage
   (e.g. 4 emeralds for a Vindicator) is taken from the inventory and held in escrow. Refused if the player is at the merc
   limit (active + posted ≥ 40) or lacks the wage.
5. **Wait for arrival**: after 1–3 minutes (only while the board's chunk is loaded), the merc spawns 24–40 blocks away,
   out of the owner's sight, and walks to the board. On reaching it the merc "signs": the contract becomes **Active**,
   the escrow is consumed, the term clock starts, the board slot frees, and the contract appears in the Job Book.
   The merc starts in **Idle** order at the board.
6. **Command and equip**: shift-right-click (empty hand) to cycle orders, right-click with a crossbow/axe/sword to arm
   Pillagers/Vindicators, or use the Job Book from anywhere.
7. **Pay wages** from the Job Book: "Pay N terms" adds N × 3 Minecraft days. No cap.
8. **If the paid time runs out**: the merc enters **Grace** for one full term: angry particles, refuses orders (Idle).
   Paying now is back pay and returns it to Active.
9. **If grace also runs out**: the merc **deserts** — it becomes a wild vanilla illager, hostile to every player.
10. **Other endings**: **Dismiss** (any time, merc walks away peacefully, no refund), **Death** (permanent, no refund).

There are no chat or action-bar messages anywhere in this flow. The Job Book and the particles are the only feedback.

## Contract state machine

```mermaid
stateDiagram-v2
    [*] --> POSTED: pin + pay first wage (escrow)
    POSTED --> CANCELLED: owner cancels (escrow refunded)
    POSTED --> CANCELLED: board broken (escrow dropped at board)
    POSTED --> EN_ROUTE: arrival delay elapsed, merc spawned
    EN_ROUTE --> CANCELLED: owner cancels / board broken (merc removed, escrow refunded/dropped)
    EN_ROUTE --> ACTIVE: merc reaches board (or path timeout)
    ACTIVE --> GRACE: remaining time reaches 0
    GRACE --> ACTIVE: owner pays enough back pay
    GRACE --> DESERTED: grace term runs out
    ACTIVE --> DISMISSED: owner dismisses
    GRACE --> DISMISSED: owner dismisses
    ACTIVE --> DEAD: merc killed
    GRACE --> DEAD: merc killed
    EN_ROUTE --> DEAD: merc killed on the way
    CANCELLED --> [*]
    DESERTED --> [*]
    DISMISSED --> [*]
    DEAD --> [*]
```

| State | Lives in | Counts toward limit | Clock runs |
|---|---|---|---|
| POSTED | Board slot | Yes | No (arrival timer instead) |
| EN_ROUTE | Board slot | Yes | No |
| ACTIVE | Job Book | Yes | Yes |
| GRACE | Job Book | Yes | Yes |
| CANCELLED, DESERTED, DISMISSED, DEAD | Job Book history (last 20) | No | — |

Notes:
- A merc killed while EN_ROUTE ends as DEAD; its escrow is consumed (no refund, consistent with U44).
- Cancelling while EN_ROUTE behaves like cancelling while POSTED (escrow refunded); the walking merc is removed silently.
- History entries are display-only.

Full rules for each transition: [07 — Contracts & payment](07-contracts-and-payment.md).
