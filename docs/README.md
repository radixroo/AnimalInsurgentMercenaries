# Animal Insurgent Mercenaries — Design Docs

Design and development plan for the mod's central feature: **hiring raid mobs as paid mercenaries**.
No code exists yet beyond the NeoForge MDK template. These docs are the source of truth for implementation.

- Mod id: `aimmercs`
- Display name: Animal Insurgent Mercenaries ("Animal" is part of the name only; there are no animal mechanics)
- Java package / Maven group: `com.radixroo.aimmercs`
- Target: Minecraft **1.21.1**, NeoForge **21.1.x**

## Reading order

| # | Doc | What it answers |
|---|---|---|
| 01 | [Overview](01-overview.md) | What the feature is, v1 scope, non-goals |
| 02 | [Decisions log](02-decisions-log.md) | Every design decision and who made it; planner defaults to review |
| 03 | [Gameplay flow](03-gameplay-flow.md) | The player journey and the contract state machine |
| 04 | [Items, blocks, tags](04-items-blocks-tags.md) | Every registered item/block/tag and recipe |
| 05 | [Broker](05-broker.md) | The NPC that sells contracts |
| 06 | [Mercenaries](06-mercenaries.md) | Hired mob behavior: orders, targeting, factions, per-type rules |
| 07 | [Contracts & payment](07-contracts-and-payment.md) | Term clock, wages, grace, desertion, dismissal, limits |
| 08 | [UI](08-ui.md) | Mercenary Board screen and Job Book screens |
| 09 | [Technical architecture](09-technical-architecture.md) | Classes, storage, networking, events, rendering, vanilla pitfalls |
| 10 | [Config](10-config.md) | Every server config key and default |
| 11 | [Assets](11-assets.md) | Art and lang files to supply |
| 12 | [Roadmap](12-roadmap.md) | Milestones with acceptance criteria |
| 13 | [Testing](13-testing.md) | Manual test matrix and debug commands |
| 14 | [Future ideas](14-future-ideas.md) | Deliberately deferred features |

## Glossary

| Term | Meaning |
|---|---|
| **Merc** | A hired Pillager, Vindicator, Evoker, Witch or Ravager. A distinct entity type from its wild vanilla counterpart. |
| **Owner** | The player who pinned the contract the merc fulfilled. |
| **Contract** (item) | A per-type item bought from the Broker (e.g. *Vindicator Contract*). Consumed when pinned. |
| **Contract** (record) | The server-side record of one hire, from posting until it ends. Shown in the Job Book. |
| **Mercenary Board** | Craftable block. Contracts are pinned here; mercs arrive here; a Broker lives near it. |
| **Broker** | Neutral illager-looking trader bound to a board. Sells the Job Book and contracts. |
| **Job Book** | Purchased tool item that opens the management UI for all of the holder's contracts. |
| **Posted** | Contract pinned and paid, merc not yet arrived. Lives on the board. |
| **Active** | Merc arrived and is paid up. Lives in the Job Book. |
| **Term** | Paid service period. Default 3 Minecraft days (72000 ticks). |
| **Wage** | Emeralds per term, per merc type. |
| **Grace** | One full term after the paid time runs out. Merc is unpaid, angry, refuses orders. |
| **Deserter** | A merc whose grace ran out. It turns back into a wild vanilla mob. |
| **Ally** (of a merc) | Its owner, the owner's other mercs, villagers, iron golems. |
| **Company color** | The owner's chosen dye color, used to tint the overlay on all their mercs. |
| **[planner default]** | A detail the user did not decide explicitly; chosen by the planner. All are listed in the decisions log for review. |

## Status

| Doc set | State |
|---|---|
| Design | Complete for v1; planner defaults pending user review |
| Implementation | Not started |
