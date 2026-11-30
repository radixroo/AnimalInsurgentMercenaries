# Balance Pass

**Task type:** Config

Playtest the complete feature without debug commands and tune the server config defaults (wages, Broker prices and XP,
term length, arrival timing, behavior radii) ([10 — Config](../10-config.md), milestone M8 in [12 — Roadmap](../12-roadmap.md)).

## Scope

- One or more full survival playthroughs: craft the board, trade up the Broker ladder, hire each type, command and arm
  mercs, pay, let a merc go into grace and desert, dismiss one, lose one in combat, defend a village raid.
- Adjust default values in `ServerConfig` where play shows a problem (e.g. wages too cheap relative to emerald income,
  arrival too slow, guard radius too small). Ranges stay as documented unless a change is justified.
- Record every changed default, with a one-line reason, in [02 — Decisions log](../02-decisions-log.md) and update
  [10 — Config](../10-config.md) (and any other doc quoting the number, e.g. 05 for prices).
- Review the open planner defaults (section B of the decisions log) with the owner using what the playtest showed.

Not covered: new features or behavior changes (open a new task for those).

## Prerequisites

- [10-mercenary-arrival](10-mercenary-arrival.md)
- [10-desertion](10-desertion.md)
- [10-mercenary-overlay-layer](10-mercenary-overlay-layer.md)
- [10-job-book-screen](10-job-book-screen.md)
- [09-blacklist-and-pvp-targeting](09-blacklist-and-pvp-targeting.md)
- [06-broker-trading](06-broker-trading.md)

## Acceptance Criteria

- A full playthrough from crafting the board to a desertion works without any `/aimmercs` command (M8 "done when").
- The whole test matrix in [13 — Testing](../13-testing.md) passes with the final defaults.
- Every changed default is reflected in `ServerConfig`, doc 10, doc 02 (and other docs quoting it); a freshly generated
  `aimmercs-server.toml` matches doc 10 exactly.
- The owner approves the final numbers.

## Technical Background

- Defaults only apply to newly generated config files; existing worlds keep their `serverconfig/aimmercs-server.toml`.
  Delete the file (or use a new world) when comparing defaults.
- SERVER config changes made by editing the file while the server runs are hot-reloaded by NeoForge's file watcher
  (`ModConfigEvent.Reloading`), which speeds up tuning; wages and prices are read at use time so they apply immediately.
- Useful vanilla references for emerald economy: villager trade prices and raid-reward Hero of the Village discounts.
