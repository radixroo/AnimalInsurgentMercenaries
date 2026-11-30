# Debug Commands

**Task type:** Programming

Create the `/aimmercs` op-level-2 debug command root and the commands that only need contract records
([13 — Testing](../13-testing.md#debug-commands-planner-default-p19)). Other subcommands are added by the tasks that
introduce what they control.

## Scope

- `command/AimMercsCommand` registered on `RegisterCommandsEvent`, root `/aimmercs`, requires permission level 2.
- Subcommands in this task:
  - `/aimmercs list [player]` — print id (short form), name, state, remaining ticks, last known position.
  - `/aimmercs time <contract> <ticks>` — set `remainingTicks` (through `ContractService`).
  - `/aimmercs spawn <type> [player]` — **record-only form for now**: creates an ACTIVE record with
    `remainingTicks = termLength` and no entity. [06-mercenary-framework](06-mercenary-framework.md) upgrades it to
    also spawn the merc at the executor's position.
  - `/aimmercs brokerxp <player> <xp>` — set broker XP.
  - `/aimmercs reset <player>` — delete all records and settings of a player (entity removal is added once mercs exist).
- Contract argument accepts the full UUID or a unique prefix shown by `list`, with tab-completion.

Added by later tasks: `tick` ([06-contract-clock](06-contract-clock.md)), `arrive`
([10-mercenary-arrival](10-mercenary-arrival.md)), entity side of `spawn` and `reset`
([06-mercenary-framework](06-mercenary-framework.md)).

## Prerequisites

- [04-contract-service](04-contract-service.md)

## Acceptance Criteria

- Non-op players cannot run or tab-complete `/aimmercs`.
- `spawn pillager` creates a record visible in `list` as "Pillager #1", ACTIVE, 72000 ticks; a second gives "#2".
- `time <c> 100` changes the remaining ticks shown by `list`.
- `brokerxp <player> 70` persists across save/reload.
- `reset <player>` empties `list` for that player; auto-name counters are reset too.
- All mutations go through `ContractService` (no direct record edits in the command class).

## Technical Background

- Brigadier: `event.getDispatcher().register(Commands.literal("aimmercs").requires(src -> src.hasPermission(2)).then(...))`.
- Arguments: `EntityArgument.player()` / `GameProfileArgument.gameProfile()` (works for offline players),
  `LongArgumentType.longArg()`, `IntegerArgumentType`, `StringArgumentType.word()` with a `SuggestionProvider` for
  contract ids, and an enum-like suggestion for merc types.
- Feedback: `source.sendSuccess(() -> Component.literal(...), false)`; failures via `source.sendFailure(...)` or throwing
  `SimpleCommandExceptionType`.
- `RegisterCommandsEvent` is on the game bus (`NeoForge.EVENT_BUS`).
