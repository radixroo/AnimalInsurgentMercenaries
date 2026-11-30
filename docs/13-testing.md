# 13 — Testing

Manual tests in a dev client (`runClient`) unless marked MP (needs a dedicated server via `runServer` + two clients, or
LAN with a second account). Use `/gamerule doDaylightCycle` and `/time add` freely; the term clock uses ticks, not
daylight, so prefer the debug commands below for time skips.

## Debug commands [planner default P19]
Op level 2. Root `/aimmercs`.
| Command | Effect |
|---|---|
| `/aimmercs list [player]` | Print the player's contract records (id, name, state, remaining ticks, position). |
| `/aimmercs time <contract> <ticks>` | Set `remainingTicks`. |
| `/aimmercs tick <ticks>` | Advance every ACTIVE/GRACE clock by N ticks (respects the online-only flag). |
| `/aimmercs arrive <board pos>` | Set all POSTED arrival timers on that board to 0. |
| `/aimmercs spawn <type> [player]` | Create an ACTIVE record + merc at the executor's position (skip board/arrival). |
| `/aimmercs brokerxp <player> <xp>` | Set broker XP. |
| `/aimmercs reset <player>` | Delete all records/settings of a player (removes their loaded mercs). |

## Test matrix

### Clock
| Id | Steps | Expected |
|---|---|---|
| T-CLOCK-1 | Spawn merc, `/aimmercs time <c> 100`, wait 5 s | State GRACE, angry particles, merc goes Idle. |
| T-CLOCK-2 | In grace, `/aimmercs tick 72000` | Merc converts to vanilla type, attacks the owner; record DESERTED. |
| T-CLOCK-3 | Config `termClockRequiresOwnerOnline=true`, owner logs out (MP), other player waits | Owner's records don't advance. |
| T-CLOCK-4 | Owner far away so merc chunk unloads; `/aimmercs tick` past desertion; owner returns | Merc deserts as soon as it loads. |

### Board and Broker
| Id | Steps | Expected |
|---|---|---|
| T-BOARD-1 | Craft board with recipe P1 | Board item obtained. |
| T-BOARD-2 | Place board | Broker appears within ~5 s, stays within 16 blocks. |
| T-BOARD-3 | Non-owner right-clicks board | Read-only screen. |
| T-BOARD-4 | Board with 2 posted contracts is broken | Escrow emeralds drop at board; records CANCELLED; Broker poofs. |
| T-BROKER-1 | Owner trades | Novice: Job Book 5, Pillager Contract 2. |
| T-BROKER-2 | Buy 2 Pillager Contracts | Level 2, Vindicator Contract offered. |
| T-BROKER-3 | Non-owner right-clicks Broker | Head shake, no screen. |
| T-BROKER-4 | Kill Broker; `/time add 24000` | New Broker; same level for owner. |
| T-BROKER-5 | Place second board far away | Its Broker shows the same owner level. |

### Pinning and arrival
| Id | Steps | Expected |
|---|---|---|
| T-PIN-1 | Pin Vindicator Contract with ≥4 emeralds | Contract consumed, 4 emeralds taken, slot shows Posted. |
| T-PIN-2 | Pin with 3 emeralds | Refused, nothing consumed. |
| T-PIN-3 | At 40 active+posted, pin | Refused "limit reached". |
| T-PIN-4 | Cancel a posted contract | 4 emeralds returned, contract item not returned. |
| T-ARRIVE-1 | `/aimmercs arrive`, owner watching the board | Merc appears out of sight 24–40 blocks away, walks in, signs (happy particles), slot freed, Job Book shows it Active with 3d 0h. |
| T-ARRIVE-2 | Enclose the board so it is unreachable | Merc placed at board after 1200 ticks. |
| T-ARRIVE-3 | Kill the merc while en route | Record DEAD, no refund. |

### Orders, targeting, factions, gear
| Id | Steps | Expected |
|---|---|---|
| T-ORDER-1 | Shift-right-click with empty hand repeatedly | Cycles Idle → Follow → Guard → Stay → Idle. |
| T-ORDER-2 | Follow; run 30 blocks away | Merc teleports to owner. |
| T-ORDER-3 | Follow; enter the Nether | Merc stays; resumes following on return. |
| T-ORDER-4 | Guard; walk away; spawn zombie inside radius | Merc attacks zombie; returns to guard point. |
| T-ORDER-5 | Stay; zombie at 20 blocks / adjacent | Pillager shoots when in range; Vindicator only hits adjacent. |
| T-ORDER-6 | Idle; spawn zombie nearby | Ignored until the zombie hits the merc. |
| T-TARGET-1 | Follow; enderman, zombified piglin, piglin nearby | Not attacked unless they hurt owner/merc. |
| T-TARGET-2 | Owner hits a cow | Merc attacks the cow. Owner hits a villager → merc does not. |
| T-TARGET-3 | Vindicator merc near creeper | Never targets it. Pillager merc does. |
| T-FACTION-1 | Merc near iron golem and villagers | No hostility either way; villagers don't flee. |
| T-FACTION-2 | Start a raid in a village with mercs | Mercs fight raiders; raiders target mercs; mercs never join the raid. |
| T-FACTION-3 | Peaceful difficulty | Mercs remain. |
| T-FACTION-4 | Sleep next to mercs at night | Allowed. |
| T-GEAR-1 | Give Vindicator a diamond sword | Stock axe deleted, sword equipped. |
| T-GEAR-2 | Then give a netherite axe | Diamond sword returned to owner. |
| T-GEAR-3 | Try to give a crossbow to Vindicator / sword to Witch | Nothing happens. |

### Per type
| Id | Steps | Expected |
|---|---|---|
| T-TYPE-1 | Evoker merc fights zombies; save and reload mid-fight | Vexes remain friendly after reload. |
| T-TYPE-2 | Owner at half health near Witch merc | Witch throws healing/regen at owner. |
| T-TYPE-3 | Ravager merc with `mobGriefing` true/false | Leaves broken only when true. |
| T-TYPE-4 | Try to mount Ravager merc | Not possible. |

### Job Book and lifecycle
| Id | Steps | Expected |
|---|---|---|
| T-BOOK-1 | Pay 3 terms | 3×wage taken, time +9d. |
| T-BOOK-2 | Pay during grace (10000 ticks into it), 1 term | Time left 62000 ticks (2d 14h). |
| T-BOOK-3 | Change company color | All owner's mercs recolor instantly. |
| T-BOOK-4 | Remote order Guard on an unloaded merc | Applied when the merc loads, at its last known position. |
| T-BOOK-5 | Lose the Job Book, buy another | All data intact. |
| T-LIFE-1 | Dismiss an active merc | Walks away, poofs; weapon lost; record DISMISSED in History. |
| T-LIFE-2 | Dismiss during grace | Allowed, same as above. |
| T-LIFE-3 | Merc killed by a skeleton | No drops/XP; History shows death message and position. |
| T-LIFE-4 | Re-load a backup chunk containing a dismissed merc | Merc discarded on load. |

### Multiplayer (MP)
| Id | Steps | Expected |
|---|---|---|
| T-MP-1 | Player B hits player A's merc | Merc fights back B only. |
| T-MP-2 | Player B hits player A (PvP on) | A's Follow/Guard mercs attack B. |
| T-MP-3 | A blacklists B | A's mercs attack B and B's mercs on sight. |
| T-MP-4 | Server `pvp=false`, A blacklists B | No attacks on B unless B hits the merc. |
| T-MP-5 | B sends a forged Pay/Dismiss payload for A's contract | Rejected by server. |

### Visual
| Id | Steps | Expected |
|---|---|---|
| T-VIS-1 | One merc of each type, each of the 16 colors | Overlay visible and tinted on all five types; vex has none. |
