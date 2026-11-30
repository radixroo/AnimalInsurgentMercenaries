# 02 — Decisions log

Every design decision, in the order it was made. **User** = decided by the project owner.
**Planner default** = chosen during planning without an explicit answer; the project owner should confirm or change these
(section B). When a later decision overrides an earlier one, the earlier one is marked *superseded*.

## A. User decisions

### Scope and identity
| # | Topic | Decision |
|---|---|---|
| U1 | Hireable types | Pillager, Vindicator, Evoker, Witch, Ravager. |
| U2 | Meaning of "Animal" in the name | Name only. No animal mechanics in this plan. |
| U3 | Minecraft version | Move from 1.21 to **1.21.1** (NeoForge 21.1.x). |
| U4 | Mod id / package | Mod id `aimmercs`; package `com.radixroo.aimmercs`. |

### Hiring mechanism
| # | Topic | Decision |
|---|---|---|
| U5 | Hiring trigger | Contract items, used through a **Mercenary Board** block: contracts are pinned to the board and illagers arrive to accept them. |
| U6 | Job Book | A tool item the player owns to view and manage contracts posted on boards and contracts held by hired mercs. |
| U7 | Contract type | *Superseded by U20.* Originally: one generic contract, player chooses the type, each type has different payment. |
| U8 | After hiring | The "signed contract" is **not an item**; it becomes an entry in the Job Book, which provides status, remote payment and dismissal. |
| U9 | Contract source | Trading only. |
| U10 | Seller | A new illager NPC (the **Broker**). |
| U11 | Payment flow | First term paid up front into escrow when pinning; renewals paid remotely from the Job Book. |
| U12 | Currency | Emeralds for now (custom currency deferred). |
| U13 | Job Book data | Server-side per player; the book is only a view. Losing the book loses nothing. |
| U14 | Broker spawning | Placing a Mercenary Board lets a Broker spawn nearby and linger. If it dies, a new one spawns after a delay. |
| U15 | Obtaining board / book | Board is crafted; Job Book is bought from the Broker. |
| U16 | Arrival | Merc spawns out of sight after a random delay and walks to the board. |
| U17 | Term length / prices | Longer terms: 1 term = **3 Minecraft days**. Wages: Pillager 3, Vindicator 4, Witch 5, Evoker 8, Ravager 12 emeralds per term. Everything server-configurable. |
| U18 | Broker defaults | One per board; wanders within 16 blocks; killable; respawns 1 Minecraft day after death; leaves if the board is broken. |
| U19 | Broker stock | Unlimited uses. |
| U20 | Broker merchandise | Sells the Job Book and **one contract item per merc type**. Villager-style unlocks: starts with Job Book + Pillager Contract, further types unlock as the player buys. *Overrides U7.* |
| U21 | Unlock ladder | Novice: Job Book 5, Pillager Contract 2 · Apprentice: Vindicator Contract 3 · Journeyman: Witch Contract 4 · Expert: Evoker Contract 6 · Master: Ravager Contract 8 (emeralds). |
| U22 | Broker progress persistence | Stored **per player** (survives Broker death, shared across all of the player's boards). |
| U23 | Who may trade with a Broker | **Owner of its board only.** |

### Board and limits
| # | Topic | Decision |
|---|---|---|
| U24 | Board capacity | 6 posted contracts per board. The board holds only *posted* contracts; once a merc arrives the contract moves to the Job Book and frees the slot. |
| U25 | Board ownership | A player may own multiple boards; only the placer can pin; others can view. |
| U26 | Merc limit | 40 per player (configurable), counting **active + posted**. |

### Behavior
| # | Topic | Decision |
|---|---|---|
| U27 | Orders | Idle, Follow, Guard position, Stay. (No "return to board".) |
| U28 | Order semantics | Idle: wanders loosely, only self-defends. Stay: stands still, engages hostiles within weapon range. Follow and Guard: proactively hunt nearby hostiles. Grace-period mercs drop to Idle. |
| U29 | Idle self-defense | Self-defends against any entity (mob or player) except the owner. |
| U30 | In-person controls | Owner shift-right-clicks with an empty hand to cycle orders; right-click with a valid weapon to equip it. Job Book does everything remotely. |
| U31 | Guard point | The merc's position when the order is given. |
| U32 | Factions | Villagers and golems are friendly to mercs and vice versa. Wild raiders are enemies and target mercs. |
| U33 | Other players | Mercs are passive to other players by default (self-defense only). |
| U34 | Blacklist | Job Book has a per-owner player blacklist; mercs are hostile to blacklisted players. |
| U35 | Other players' mercs | Treated the same as their owner would be (passive, or hostile if that owner is blacklisted). |
| U36 | Extra targets | Neutral mobs if provoked (they attacked the owner or the merc); players attacking the owner; the owner's target; melee mercs skip creepers. |
| U37 | Friendly fire | **On.** No special filtering of projectiles/area attacks against allies. |
| U38 | Dimensions | Mercs don't follow across dimensions; a Following merc keeps its order and waits until the owner returns. |

### Payment lifecycle
| # | Topic | Decision |
|---|---|---|
| U39 | Term clock | Runs on world time. Server config flag makes it advance only while the owner is online. |
| U40 | Expiry | After paid time runs out, merc stays one more term unpaid, emitting angry-villager-style particles. If still unpaid at the end of that term it turns hostile to the owner. *(Replaced the original "despawn on expiry" idea.)* |
| U41 | Grace behavior | Merc refuses orders (goes Idle). Payment during grace is back pay (clock continuous). |
| U42 | Desertion | Merc becomes a wild vanilla illager (hostile to all players, normal despawning). |
| U43 | Prepay cap | None. |
| U44 | Death | Permanent, no refund. |
| U45 | Dismiss / Cancel | Dismiss: merc leaves peacefully, no refund. Cancel a posted contract: escrow refunded, contract item not returned. |
| U46 | Dismiss during grace | Allowed. |
| U47 | Notifications | None. The Job Book is the only status surface. |

### Gear, looks, extras
| # | Topic | Decision |
|---|---|---|
| U48 | v1 extras | Witch supports allies; equip custom gear. (Renaming and Ravager mount deferred.) |
| U49 | Gear | Weapons only in v1 (vanilla models don't render armor). |
| U50 | Gear on death / desertion | Lost with the merc. |
| U51 | Gear on dismiss | Lost. |
| U52 | Weapon swap | Stock weapon destroyed; previously player-given weapon returned to the player. |
| U53 | Witch healing | Owner + owner's mercs. |
| U54 | Ravager block breaking | Vanilla behavior (follows `mobGriefing`). |
| U55 | Merc look | An overlay texture drawn over the normal model, color chosen in the Job Book. |
| U56 | Overlay color scope | Per player ("company color"), 16 dye colors. |
| U57 | Art | Provided by the project owner. Docs list exact files needed. |

## B. Planner defaults (please review)

| # | Topic | Default | Where |
|---|---|---|---|
| P1 | Board recipe | Planks ×3 top row; paper, emerald, paper middle; stick, empty, stick bottom. | 04 |
| P2 | Board broken with posted contracts | Posted contracts cancelled; escrow emeralds dropped at the board; contract items not returned; en-route mercs removed. | 04, 07 |
| P3 | Who can break a board | Anyone who can break blocks there (protection is the server's job). Breaking always triggers P2. | 04 |
| P4 | Ravager | Arrives without a rider. | 06 |
| P5 | Broker XP per trade | Job Book 5, Pillager 5, Vindicator 10, Witch 15, Evoker 20, Ravager 20; vanilla level thresholds 10 / 70 / 150 / 250. | 05 |
| P6 | Broker first spawn | 100 ticks (5 s) after the board is placed. | 05 |
| P7 | Arrival delay / distance | Random 1200–3600 ticks (1–3 min); spawn 24–40 blocks from the board; path timeout 1200 ticks, then placed at the board. | 07 |
| P8 | Hostile definition | `Enemy` and not `NeutralMob`, minus tag `aimmercs:merc_never_target` (default: piglin), plus tag `aimmercs:merc_always_target` (default empty). | 06 |
| P9 | Owner's target exclusions | Mercs won't join attacks on the owner's own mercs or tamed pets, villagers, or iron golems. | 06 |
| P10 | PvP setting | Config `mercsRespectPvp` (default true): when server PvP is off, mercs never target players except in self-defense. | 06, 10 |
| P11 | Auto-names | "Pillager #N" etc., N counting per owner per type, never reused. | 08 |
| P12 | History | Job Book keeps the last 20 ended contracts per player. | 08 |
| P13 | Follow teleport | Teleport to owner when farther than 12 blocks, same dimension, wolf-like; nothing happens while the merc's chunk is unloaded. | 06 |
| P14 | Guard radius | 12 blocks. | 06, 10 |
| P15 | Death drops | Nothing: no loot table drops, no XP. | 06 |
| P16 | Payment source | Currency is taken from the player's main inventory only (not ender chest or containers). | 07 |
| P17 | Wild-type conversion on load | If desertion or dismissal happens while a merc is unloaded, it is applied the next time the merc loads. | 07, 09 |
| P18 | Vexes | Hired Evokers summon a separate "Hired Vex" entity type; no overlay on it. | 06, 11 |
| P19 | Debug commands | `/aimmercs ...` op-level-2 commands for testing (see 13). | 13 |
| P20 | Hostile mobs vs mercs | Vanilla hostiles (zombies, skeletons...) don't proactively target mercs; they only retaliate. Only wild raiders proactively target mercs (U32). | 06 |
| P21 | Natural spawning | Mercs never spawn naturally; registered with `MobCategory.MISC`. | 09 |
| P22 | Sleeping | Mercs never prevent any player from sleeping. Deserters (vanilla mobs) do, as normal. | 06 |
| P23 | Merc killed while en route | Record DEAD, escrow consumed, no refund. | 03, 07 |
| P24 | Cancel while en route | Same as cancelling a posted contract (escrow refunded); the walking merc is removed silently. | 03, 07 |
| P25 | Contract items | Stack to 16; not craftable; in no loot tables; in the mod's creative tab. | 04 |
| P26 | Board placed by a non-player (e.g. dispenser) | Has no owner and is inert. | 04 |
| P27 | Board block properties | Wood-like (axe, hardness 2.5, flammable), horizontal facing, drops itself. | 04 |
| P28 | Broker price item | Config `broker.priceItem` (default emerald), separate from the wage currency tag. Prices capped at 64. | 04, 10 |
| P29 | Default company color | Red. | 06, 09 |
| P30 | Witch support | Heals allies below 50 % health within 16 blocks; Healing if ally health ≤ 4, else Regeneration; 3 s cooldown. | 06, 10 |
| P31 | Blacklist size | No limit. Names resolved via the server's profile cache (player must have joined before). | 08 |
| P32 | Broker behavior | Spawns 2–8 blocks from the board; flees zombies and wild raiders; seeks shelter at night; levels up instantly on purchase; stale-UUID guard schedules a respawn. | 05 |
| P33 | Arrival details | Spawn point must not be in the owner's line of sight; merc ignores combat unless attacked while walking in; signs within 3 blocks of the board; starts in Idle. Stock weapons: Pillager crossbow, Vindicator iron axe. | 07 |
| P34 | Evoker / Vindicator quirks | Hired Evoker doesn't cast the sheep "wololo" spell; hired Vindicator ignores the "Johnny" name. | 06 |
| P35 | Ravager riders | Nothing can ride a hired Ravager in v1 (not mobs, not players). | 06 |
| P36 | Idle wandering | Stays within about 16 blocks of where it became Idle. | 06 |
| P37 | Dismissal walk-away | Walks away for up to 200 ticks, then despawns with poof particles; defends itself but never attacks the former owner. | 07 |
| P38 | Grace particles | 1–2 angry-villager particles every 40 ticks, server-sent. | 06 |
| P39 | Clock granularity | Clock advances in 20-tick steps. Wage charged is the config value at payment time. | 07 |
| P40 | Proactive search radius | Follow/Guard mercs look for hostiles within 16 blocks. | 06, 10 |
