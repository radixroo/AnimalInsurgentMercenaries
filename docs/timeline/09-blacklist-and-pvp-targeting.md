# Blacklist and PvP Targeting

**Task type:** Programming

Make mercs hostile to the owner's blacklisted players and their mercs, and honor the server's PvP setting
([06 — Extra targets](../06-mercenaries.md#extra-targets-u34-u35-u36), [06 — Players and PvP](../06-mercenaries.md#players-and-pvp-p10), U33–U35).

## Scope

- Target priority #4: blacklisted players and mercs owned by blacklisted players, within the proactive radius
  (FOLLOW/GUARD) or attack range (STAY). Reads the blacklist from `PlayerMercData` at use time.
- Other players and their mercs are otherwise passive targets (only reachable via #1–#3).
- PvP rule (P10): with `behavior.mercsRespectPvp = true` and server `pvp=false`, priorities 1, 3 and 4 skip players and
  other players' mercs. Self-defense (#2) always applies.
- Changes to the blacklist take effect without reloading the mercs.

## Prerequisites

- [08-mercenary-targeting](08-mercenary-targeting.md)
- [08-job-book-server-actions](08-job-book-server-actions.md) (blacklist add/remove)

## Acceptance Criteria

Multiplayer (dedicated server + two clients, or LAN with a second account):

- T-MP-1: player B hits player A's merc → the merc fights back against B only.
- T-MP-2: B hits A with PvP on → A's Follow/Guard mercs attack B.
- T-MP-3: A blacklists B → A's mercs attack B and B's mercs on sight.
- T-MP-4: server `pvp=false`, A blacklists B → no attacks on B unless B hits the merc.
- Removing B from the blacklist stops new attacks on B.
- B's mercs (A not blacklisted by B) don't retaliate against A's mercs unless hit (self-defense only).

## Technical Background

- `server.isPvpAllowed()` reflects `server.properties` `pvp`.
- Player-owned mercs of other players are found via the `Mercenary` interface's `ownerId`.
- `TargetingConditions` filters out spectators and creative players automatically; keep that.
- Avoid querying `MercenaryData` every tick per merc: check at goal `canUse()` intervals (vanilla target goals use
  `reducedTickDelay(10)` random intervals).
