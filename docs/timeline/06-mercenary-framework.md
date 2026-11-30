# Mercenary Framework

**Task type:** Programming

Create the shared mercenary foundation (`Mercenary` interface + `MercCommon`) and the first two hired entity types,
`HiredPillager` and `HiredVindicator`, with every universal override except orders, targeting, factions and weapons
([06 — Mercenaries](../06-mercenaries.md), [09 — Entity strategy](../09-technical-architecture.md#entity-strategy)).
Part of milestone M3.

## Scope

- `Mercenary` interface and `MercCommon` helper holding: `contractId`, `ownerId`, `order`, `guardPos`, `unpaid`,
  `givenWeapon`, `companyColor`; save/load of these fields; synced data for `companyColor` and `unpaid`.
- `HiredPillager extends Pillager`, `HiredVindicator extends Vindicator`, registered as `aimmercs:hired_pillager` /
  `aimmercs:hired_vindicator` with `MobCategory.MISC`, vanilla dimensions and vanilla attributes.
- Universal overrides (checklist in doc 09): persistent, not removed in Peaceful, never prevents sleeping, never joins
  raids / never captain / no banners, never picks up items (Pillager inventory unused), no loot, no XP, equipment drop
  chances 0.
- `registerGoals()` keeps only the vanilla movement/attack goals needed, adds a float goal and look goals, and
  **no target goals** yet (targeting arrives in [08-mercenary-targeting](08-mercenary-targeting.md)).
- Stock weapons on spawn: Pillager crossbow, Vindicator iron axe (P33).
- Record ↔ entity sync: a `MercType → EntityType` mapping; on `EntityJoinLevelEvent` refresh `order`, `unpaid`,
  `companyColor` from the record; the `ContractService` change listener pushes the same fields to a loaded merc.
- `lastKnownPos`/`lastKnownDim` updated every 100 ticks while loaded and on unload (`EntityLeaveLevelEvent`).
- Renderers extending `PillagerRenderer` / `VindicatorRenderer` (no overlay yet), spawn eggs (creative only; a spawn-egg
  merc has no record and is discarded by orphan handling later — acceptable), lang entity names.
- Append both type ids to `data/aimmercs/tags/entity_type/mercenaries.json`.
- Upgrade `/aimmercs spawn <type> [player]` to create the ACTIVE record **and** a merc entity at the executor's position
  (for the two types implemented so far); upgrade `/aimmercs reset` to discard the player's loaded mercs.

Not covered: orders ([07-mercenary-orders](07-mercenary-orders.md)), factions ([07-mercenary-factions](07-mercenary-factions.md)),
weapons ([07-mercenary-weapons](07-mercenary-weapons.md)), death/orphans ([07-mercenary-death-and-orphans](07-mercenary-death-and-orphans.md)),
the other three types.

## Prerequisites

- [04-contract-service](04-contract-service.md)
- [05-debug-commands](05-debug-commands.md)
- [03-entity-type-tags](03-entity-type-tags.md)
- [02-server-config](02-server-config.md)

## Acceptance Criteria

- `/aimmercs spawn pillager` and `/aimmercs spawn vindicator` create a record and a merc holding its stock weapon.
- Mercs survive save/reload with all saved fields intact and the record ↔ entity link preserved.
- T-FACTION-3: switching to Peaceful does not remove mercs.
- T-FACTION-4: the player can sleep next to mercs at night.
- Mercs don't pick up dropped items, don't despawn when the player walks 128+ blocks away and returns, and drop no loot/XP
  when killed with `/kill`.
- Mercs are in `#aimmercs:mercenaries`.
- `lastKnownPos` in `/aimmercs list` updates as the merc moves and after its chunk unloads.

## Technical Background

- Subclassing vanilla mobs keeps their combat, animation and model. The entity type is new, so vanilla type-keyed
  systems (villager panic sensor, `ILLAGER_FRIENDS` tag, raid wave lists) don't include mercs automatically.
- `EntityType.Builder.of(HiredPillager::new, MobCategory.MISC).sized(0.6F, 1.95F).clientTrackingRange(8).build("hired_pillager")`;
  attributes via `EntityAttributeCreationEvent#put(type, Pillager.createAttributes().build())`.
- Overrides to know (verify names in 1.21.1 Mojmap): `removeWhenFarAway(double)`, `shouldDespawnInPeaceful()`,
  `Monster#isPreventingPlayerRest(Player)`, `Raider#canJoinRaid()` / `setCanJoinRaid(false)`,
  `PatrollingMonster#canBeLeader()`, `Raider#isCaptain()`, `Mob#canPickUpLoot()` / `wantsToPickUp`,
  `Pillager#wantsItem`, `getDefaultLootTable()` → `BuiltInLootTables.EMPTY`, the base-XP-reward method → 0,
  `setDropChance(EquipmentSlot.MAINHAND, 0f)`.
- `registerGoals()` is called from the `Mob` constructor; the subclass override runs before subclass fields are
  initialised — don't read instance fields inside it. Don't call `super.registerGoals()` (it adds player/villager target
  goals); re-add the needed vanilla goals explicitly (`RangedCrossbowAttackGoal`, `MeleeAttackGoal` variant used by
  Vindicator, `FloatGoal`, `LookAtPlayerGoal`, `RandomLookAroundGoal`).
- Synced data in 1.20.5+: `SynchedEntityData.defineId(HiredPillager.class, EntityDataSerializers.INT)` and override
  `defineSynchedData(SynchedEntityData.Builder)` calling super first. Since the IDs are per-class, define them in each
  hired class (or pass the accessor into `MercCommon`).
- Saved data: `addAdditionalSaveData(CompoundTag)` / `readAdditionalSaveData(CompoundTag)`, `tag.putUUID`.
- Renderers: `event.registerEntityRenderer(ModEntities.HIRED_PILLAGER.get(), PillagerRenderer::new)` compiles because the
  provider's type parameter accepts the subclass; if a renderer's generics reject it, write a thin renderer with the same
  model and vanilla texture.
- `EntityJoinLevelEvent` fires on both sides and also for chunk-loaded entities; guard with `!level.isClientSide()`.
