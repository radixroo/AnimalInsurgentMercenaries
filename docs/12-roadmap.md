# 12 — Roadmap

Milestones are ordered by dependency. Each ends in a playable, testable state. Test ids refer to [13](13-testing.md).

## M0 — Project setup
- Update `gradle.properties`: `minecraft_version=1.21.1`, `minecraft_version_range=[1.21.1]`, latest stable
  `neo_version` 21.1.x (from projects.neoforged.net), matching `parchment_minecraft_version` / `parchment_mappings_version`
  for 1.21.1, `mod_id=aimmercs`, `mod_name=Animal Insurgent Mercenaries`, `mod_group_id=com.radixroo.aimmercs`,
  license as the owner decides.
- Move sources to `com.radixroo.aimmercs`; main class `AimMercs` with `MODID = "aimmercs"`.
- Delete the template's example block, item, creative tab, and example config entries; move lang to `assets/aimmercs/`.
- Set up datagen run if used.

**Done when:** `gradlew build` succeeds and `runClient` loads a world with the mod listed as "Animal Insurgent Mercenaries".

## M1 — Data model, config, clock
- `ServerConfig` with every key in [10](10-config.md).
- `ContractRecord`, enums, `PlayerMercData`, `MercenaryData` SavedData with codecs; `ContractService` skeleton.
- `ContractClock` (ACTIVE → GRACE → DESERTED transitions on records only; entity side comes in M7).
- Debug commands to create fake records and inspect them (13).

**Done when:** T-CLOCK-1..4 pass using debug commands and records survive a save/reload.

## M2 — Items, board, Broker, trading
- Items + tags + creative tab; board block, block entity, recipe, board registry.
- Broker entity, model, renderer, spawning, wandering radius, respawn, leaving when board breaks.
- Owner-only trading with per-player XP ladder.

**Done when:** T-BOARD-*, T-BROKER-* pass.

## M3 — First mercs: Pillager and Vindicator
- `Mercenary` interface, `MercCommon`, `HiredPillager`, `HiredVindicator`, renderers (no overlay yet).
- Orders (IDLE/FOLLOW/GUARD/STAY), in-person cycling, targeting rules, faction handling (golem event, wild raider goal,
  alliance fix from V1), persistence/peaceful/sleep/loot overrides.
- Weapon equip rules.
- Spawn via debug command with a fake record.

**Done when:** T-ORDER-*, T-TARGET-*, T-FACTION-*, T-GEAR-* pass for these two types.

## M4 — Evoker (+ HiredVex), Witch, Ravager
- Per-type rules from [06](06-mercenaries.md).

**Done when:** T-TYPE-* pass and M3 tests pass for these types too.

## M5 — Pinning and arrival
- Board menu + screen, pin validation, escrow, arrival timer, spawn-out-of-sight, walk-in, signing, path timeout.
- Cancel (board screen) and board-break cancellation.

**Done when:** T-PIN-*, T-ARRIVE-* pass.

## M6 — Job Book UI and networking
- Payload registration, snapshot, all C2S actions with server validation.
- Job Book screen: Active, Posted, Settings (color, blacklist), History.

**Done when:** T-BOOK-* pass, including validation tests with a second (non-owner) player.

## M7 — Lifecycle: grace, desertion, dismissal, death
- Grace particles/behavior, payments and back pay, desertion conversion (loaded and pending), dismissal walk-away
  (loaded and pending), death handling, orphan discard, blacklist targeting, PvP respect.

**Done when:** T-LIFE-*, T-MP-* pass.

## M8 — Overlay rendering, assets, balance
- `MercOverlayLayer` for all five types, company color sync.
- Swap placeholders for the owner's art.
- Balance pass on wages/prices in a playtest; adjust config defaults if needed (and update docs 02/10).

**Done when:** T-VIS-* pass and a full playthrough from crafting the board to a desertion works without debug commands.
