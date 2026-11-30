# 09 — Technical architecture

Target: Minecraft 1.21.1, NeoForge 21.1.x, Java 21, Mojang mappings + Parchment, ModDevGradle (as in the MDK).

## Package layout (`com.radixroo.aimmercs`)
```
AimMercs.java                    @Mod entry; registers DeferredRegisters, config, payloads
registry/
  ModItems, ModBlocks, ModBlockEntities, ModEntities, ModMenus, ModCreativeTabs, ModTags
config/
  ServerConfig.java              ModConfigSpec, type SERVER (see 10-config)
contract/
  ContractRecord.java            data + codec
  ContractState.java, MercType.java, MercOrder.java, PendingAction.java
  MercenaryData.java             SavedData: per-player data + board registry
  PlayerMercData.java            contracts, company color, blacklist, broker xp, name counters
  ContractService.java           all mutations (pin, pay, cancel, dismiss, order, desert) — single entry point
  ContractClock.java             server tick handler
block/
  MercenaryBoardBlock.java, MercenaryBoardBlockEntity.java
entity/
  broker/Broker.java, broker/BrokerTrades.java
  merc/MercCommon.java           shared logic (interface + helper) used by every hired class
  merc/HiredPillager.java, HiredVindicator.java, HiredEvoker.java, HiredWitch.java, HiredRavager.java, HiredVex.java
  merc/goal/...                  FollowOwnerGoal, GuardGoal, StayGoal, owner-hurt goals, hostile target goal, witch support goal
event/
  CommonEvents.java              game-bus handlers (see Events)
menu/
  BoardMenu.java
network/
  payloads (see Networking)
item/
  JobBookItem.java, ContractItem.java
client/
  ClientSetup.java, renderers, MercOverlayLayer.java, BrokerModel.java, BoardScreen.java, JobBookScreen.java
command/
  AimMercsCommand.java           debug commands (13-testing)
```

## Registration
- `DeferredRegister.Items`, `.Blocks`, `BLOCK_ENTITY_TYPE`, `ENTITY_TYPE`, `MENU`, `CREATIVE_MODE_TAB`.
- Entity types: built with `EntityType.Builder.of(Factory, MobCategory.MISC)` and the **same dimensions** as the vanilla
  type (P21). Attributes: `EntityAttributeCreationEvent` using the vanilla `createAttributes()` of each parent
  (e.g. `Pillager.createAttributes()`, `Vex.createAttributes()`, `Villager`-style for the Broker).
- Spawn eggs for every new entity type, creative tab only, for testing.
- Data generation (recommended): recipes, tags, lang, item models via NeoForge datagen (`GatherDataEvent`).

## Entity strategy
Each hired class **extends the vanilla class** and implements a shared `Mercenary` interface; shared logic lives in
`MercCommon` (Java has no multiple inheritance, so the five classes delegate to it).

Checklist every hired class must implement:
| Concern | How |
|---|---|
| AI | Override `registerGoals()`: keep the vanilla attack/movement goals of the parent, add order goals, replace **all** target goals with the merc target goals (06). Do not call `super.registerGoals()` blindly — re-add the needed vanilla goals explicitly, because the vanilla ones target players/villagers/golems. |
| Raids | Override so it can never join a raid (`setCanJoinRaid(false)` on spawn and/or override `canJoinRaid()` to return false), never becomes a patrol leader, `canBeLeader()` false. |
| Persistence | `setPersistenceRequired()` on spawn; `removeWhenFarAway` false; `shouldDespawnInPeaceful()` false. |
| Sleep | `isPreventingPlayerRest(Player)` returns false. |
| Alliance | `isAlliedTo(Entity)` per 06. |
| Loot | No loot table (`getDefaultLootTable` returns empty/none), `getExperienceReward` 0, equipment drop chances 0. |
| Items | `canPickUpLoot` false; Pillager `wantsItem` false. |
| Interaction | Override `mobInteract` for owner shift-click cycling and weapon equip. |
| Save | `addAdditionalSaveData` / `readAdditionalSaveData` for the fields in 06. |
| Sync | `SynchedEntityData` for `companyColor` and `unpaid`. |
| Ravager | Override rider acceptance so nothing can ride it. |
| Evoker | Replace the summon goal so it spawns `HiredVex`; remove the wololo goal. |
| Witch | Replace target goals; override `performRangedAttack` potion choice per 06; add support goal. |
| Vindicator | Ignore the "Johnny" flag. |

### Desertion conversion
Use `Mob.convertTo(EntityType, boolean keepEquipment)` (fires NeoForge's living-conversion events), with the vanilla
type. Afterwards on the new mob: clear persistence, set main-hand drop chance 0, copy health. Mark the record DESERTED.

## Data storage
- **`MercenaryData extends SavedData`**, stored on the **overworld** (`server.overworld().getDataStorage()`), so it is
  global across dimensions and available even when the owner is offline.
  - `Map<UUID, PlayerMercData> players`
  - `Map<UUID, BoardEntry> boards` (boardId → owner, dimension, pos) — the board registry.
- `PlayerMercData`: list of `ContractRecord` (live + last 20 history), `DyeColor companyColor` (default RED, P29),
  `Set<UUID> blacklist`, `int brokerXp`, `Map<MercType, Integer> nameCounters`.
- All writes go through `ContractService`, which calls `setDirty()`.
- Use Codecs for serialization (SavedData in 1.21.1 uses `SavedData.Factory` with load/save via `CompoundTag` and
  `HolderLookup.Provider`).
- Why not player attachments: attachments are only loaded while the player is online, but the clock, desertion and
  board logic must work with the owner offline (U39).

## Events (NeoForge game bus unless noted)
| Event | Use |
|---|---|
| `ServerTickEvent.Post` | `ContractClock`: every 20 ticks advance clocks, trigger GRACE/DESERTED transitions, apply desertion to loaded mercs. |
| `EntityJoinLevelEvent` | (a) For **wild** raiders (`Raider` and not a merc): add a `NearestAttackableTargetGoal` for mercs (U32). (b) For mercs: reconcile with the record (orphan discard, `pendingAction`, refresh order/color). |
| `LivingChangeTargetEvent` | Cancel when an `IronGolem` tries to target a merc, unless that merc is the golem's last attacker. Also cancel any merc → ally target as a safety net. |
| `LivingDeathEvent` | Merc death → record DEAD; Broker death → schedule respawn on its board (via board registry). |
| `EntityLeaveLevelEvent` | Save `lastKnownPos` when a merc unloads. |
| `PlayerEvent.PlayerLoggedInEvent` | Nothing required (no notifications); optional: sync company color cache. |
| `RegisterCommandsEvent` | Debug commands. |
| `RegisterPayloadHandlersEvent` (mod bus) | Payload registration. |
| `EntityAttributeCreationEvent` (mod bus) | Attributes. |
| `EntityRenderersEvent.RegisterRenderers` / `RegisterLayerDefinitions` (mod bus, client) | Renderers, Broker model layer. |
| `RegisterMenuScreensEvent` (mod bus, client) | Board screen. |
| `BuildCreativeModeTabContentsEvent` / own tab | Creative tab. |

## Networking
Register with `RegisterPayloadHandlersEvent` → `PayloadRegistrar` (version "1"). Each payload is a `record` implementing
`CustomPacketPayload` with a `StreamCodec`.

| Payload | Direction | Content |
|---|---|---|
| `OpenJobBookS2C` / `JobBookSnapshotS2C` | S→C | Full snapshot of the player's data for the book (active, posted, settings, history, limit counts, wages). |
| `PayContractC2S` | C→S | contractId, terms N |
| `SetOrderC2S` | C→S | contractId, order |
| `DismissContractC2S` | C→S | contractId |
| `CancelContractC2S` | C→S | contractId |
| `SetCompanyColorC2S` | C→S | dye id |
| `BlacklistAddC2S` / `BlacklistRemoveC2S` | C→S | name / UUID |
| `PinContractC2S` | C→S | (board menu button) |
| `ActionResultS2C` | S→C | success/error translation key, shown in the open screen |

Server handlers **always** re-validate: sender is the contract owner, state allows the action, amounts, limits.
After any change, the server sends a fresh snapshot to the owner if their book or board screen is open.

## Rendering
- Each hired type registers a renderer that **extends the vanilla renderer** of its parent
  (`PillagerRenderer`, `VindicatorRenderer`, `EvokerRenderer`, `WitchRenderer`, `RavagerRenderer`; `VexRenderer` for
  `HiredVex`) and adds `MercOverlayLayer`.
  - If a vanilla renderer's generic type doesn't accept the subclass, write a thin renderer with the same model/texture.
- `MercOverlayLayer`: renders the parent model again with the overlay texture `textures/entity/overlay/<type>.png`
  using `RenderType.entityTranslucent` (or cutout), with color = the dye's texture diffuse color from `companyColor`.
- Broker: `BrokerRenderer` + `BrokerModel` (illager geometry, own model layer location registered with
  `IllagerModel.createBodyLayer()`).

## Configuration
`ModConfigSpec` registered as `ModConfig.Type.SERVER` (per-world, synced to clients). Keys in [10](10-config.md).
Contract item tooltips read wages from the synced server config.

## Vanilla behaviors to verify during implementation
These are known or likely pitfalls. Each must be checked in the 1.21.1 decompiled source and handled; the expected
handling is given.

| # | Risk | Expected handling |
|---|---|---|
| V1 | Wild illagers may treat mercs as allies through the vanilla illager alliance check (`isAlliedTo` on `AbstractIllager` / `Raider`, based on entity type tags such as `ILLAGER_FRIENDS` or on `instanceof`). If it uses `instanceof`, wild illagers won't attack mercs. | Merc types must not be in the vanilla tag. If the check is `instanceof`-based, add a mixin on that `isAlliedTo` to return false when exactly one side is a non-deserter merc. Note: a merc is a subclass, so `instanceof AbstractIllager` is true for hired Pillager/Vindicator/Evoker. |
| V2 | `TargetingConditions` rejects allied targets, so V1 also blocks the merc-targeting goal added to wild raiders. | Covered by V1 fix. |
| V3 | `Raider.aiStep` auto-joins nearby raids. | Raid-join disabled (checklist). Test inside a raid. |
| V4 | Ravager roar damages non-illager entities nearby, including the owner. | Accepted (friendly fire on, U37). |
| V5 | Vanilla vexes don't persist their owner and target players. | `HiredVex` (P18). |
| V6 | Villager panic uses a sensor keyed by **entity type**. | Custom types are not in it → villagers don't flee. Verify. |
| V7 | Iron golems target `Enemy` mobs (mercs are `Monster` → `Enemy`). | `LivingChangeTargetEvent` cancel. |
| V8 | Natural-spawn mob cap: persistent mobs should be excluded from the cap count; also mercs are MISC. | Verify; 40 mercs must not suppress hostile spawning. |
| V9 | `Monster` subclasses are removed in Peaceful; `Monster`s prevent sleeping. | Checklist overrides. |
| V10 | Pillagers have an inventory and pick up items; Vindicators/Pillagers carry raid banners. | Disabled. |
| V11 | Evoker fangs skip `isAlliedTo` targets (so fangs won't hit allies even with friendly fire on). | Accepted as vanilla behavior. |
| V12 | Witch potion selection treats `Raider` targets as allies to heal. | Replace with owner/own-merc logic; wild raiders must be attacked, not healed. |
| V13 | Dismissal walk-away and arrival walk-in must not be interrupted by order goals. | Use high-priority goals gated on state. |
