# Server Config

**Task type:** Programming

Implement `config/ServerConfig`: a NeoForge SERVER config containing every key, default and range from
[10 — Config](../10-config.md). Later tasks read all numbers from here instead of hard-coding them.

## Scope

- `ModConfigSpec` with sections `[contracts]`, `[wages]`, `[arrival]`, `[broker]`, `[behavior]` and every key listed in
  doc 10, with comments, defaults and ranges exactly as documented.
- Registered as `ModConfig.Type.SERVER` from the mod constructor.
- Cross-field validation for "≥ min" keys (`delayMaxTicks ≥ delayMinTicks`, `spawnDistanceMax ≥ spawnDistanceMin`):
  clamp at read time (e.g. effective max = `max(min, max)`) rather than rejecting the file.
- `broker.priceItem` validated as an existing item id; fall back to `minecraft:emerald` if invalid.
- Convenience accessors (e.g. wage by merc type) are welcome but the merc type enum lives in
  [02-contract-domain-model](02-contract-domain-model.md); accessors that need it can be added there or later.
- Translation keys for config option names (`aimmercs.configuration.<key>`) added to `en_us.json`.

## Prerequisites

- [01-project-setup](01-project-setup.md)

## Acceptance Criteria

- Creating a new world produces `<world>/serverconfig/aimmercs-server.toml` with all five sections and every key at its
  documented default.
- Editing a value to something out of range is corrected to the default/clamped on load (NeoForge behavior) with a log
  warning.
- The NeoForge in-game config screen lists the options with readable names.
- Values are readable on a connected client (server configs are synced), verified e.g. with a temporary log on join.

## Technical Background

- `ModConfigSpec.Builder` with `push("contracts")` / `pop()`, `defineInRange(key, default, min, max)` for ints/longs/
  doubles, `define(key, default)` for booleans, and `define(key, default, validator)` for the item id string.
  `comment(...)` and `translation(...)` before each define.
- Register with `modContainer.registerConfig(ModConfig.Type.SERVER, ServerConfig.SPEC)`. SERVER configs live per world in
  `serverconfig/`, are loaded when the server starts and are **synced to clients** on login.
- Reading a `ConfigValue` before the config is loaded throws; never read config values in static initializers or at
  registration time (e.g. item properties), only at runtime.
- `ModConfigEvent.Loading` / `ModConfigEvent.Reloading` fire on the mod bus when values (re)load; use them if a cached
  derived value is needed.
- Adding a config screen in the mod list: `modContainer.registerExtensionPoint(IConfigScreenFactory.class, ConfigurationScreen::new)`
  on the client.
