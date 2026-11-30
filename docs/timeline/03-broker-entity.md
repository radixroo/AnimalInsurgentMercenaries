# Broker Entity

**Task type:** Programming

Register the Broker entity type with its model, renderer and wandering/fleeing AI, bound to a board position
([05 — Broker](../05-broker.md#identity), [05 — Behavior](../05-broker.md#behavior)). Trading and board-driven spawning
come in later tasks.

## Scope

- `entity/broker/Broker extends AbstractVillager`: persistent, health 20, `MobCategory.MISC`, stores `boardPos` and
  `boardId` in saved data.
- AI: wander within `broker.wanderRadius` of the board (`restrictTo`), flee zombies and wild raiders like the Wandering
  Trader, go to a roofed spot near the board at night, look at players, float in water.
- Disabled villager features: no breeding (`getBreedOffspring` returns null), no professions, no beds/sleep, no gossip,
  no zombie-villager conversion.
- Trading stubs: `updateTrades` / `rewardTradeXp` empty; right-click does nothing yet.
- Client: `BrokerModel` (own class, illager geometry, arms crossed, supports the head-shake animation driven by the
  unhappy counter) on its own `ModelLayerLocation`, `BrokerRenderer` using `textures/entity/broker.png`.
- Attributes via `EntityAttributeCreationEvent`; spawn egg in the creative tab; lang key `entity.aimmercs.broker`.

Not covered: spawning from the board, respawn, leaving ([05-broker-spawning-and-lifecycle](05-broker-spawning-and-lifecycle.md));
trades ([06-broker-trading](06-broker-trading.md)).

## Prerequisites

- [02-registry-scaffolding](02-registry-scaffolding.md)
- [02-server-config](02-server-config.md)
- [01-broker-texture](01-broker-texture.md)

## Acceptance Criteria

- A spawn-egg Broker renders with the illager model, crossed arms and the broker texture.
- A Broker given a board position (e.g. via spawn egg near a test position set by a temporary debug hook) stays within
  `wanderRadius` of it.
- Brokers flee from zombies and wild Pillagers/Vindicators; zombies and wild raiders attack Brokers (vanilla targeting of
  `AbstractVillager`).
- Brokers never despawn, don't breed, don't take jobs, don't sleep in beds, and don't convert to zombie villagers when
  killed by zombies.
- Save/reload keeps the Broker and its board binding.

## Technical Background

- `AbstractVillager` provides `Merchant`, `MerchantOffers`, trading-player tracking and the unhappy counter
  (`setUnhappyCounter`), but its abstract methods (`updateTrades`, `rewardTradeXp`, `getBreedOffspring`, `showProgressBar`)
  must be implemented. The Wandering Trader (`WanderingTrader`) is the closest vanilla reference for goals
  (`AvoidEntityGoal`, `TradeWithPlayerGoal`, `LookAtTradingPlayerGoal`, `MoveTowardsRestrictionGoal`, `WaterAvoidingRandomStrollGoal`).
- Zombie-villager conversion is handled in `Zombie.killedEntity` for `Villager` instances only, so an `AbstractVillager`
  subclass that isn't `Villager` is not converted — verify.
- `IllagerModel<T extends AbstractIllager>` cannot be used for a non-illager; create `BrokerModel` with the same parts,
  registering its layer via `EntityRenderersEvent.RegisterLayerDefinitions` with `IllagerModel::createBodyLayer`.
  The villager head-shake is implemented in `VillagerModel.setupAnim` via the unhappy counter; replicate that on the head.
- Attributes: `EntityAttributeCreationEvent#put(type, Mob.createMobAttributes().add(Attributes.MOVEMENT_SPEED, 0.5)...)`,
  mirroring the villager's values.
- Entity type: `EntityType.Builder.of(Broker::new, MobCategory.MISC).sized(0.6F, 1.95F).build("broker")`.
- Persistence: `setPersistenceRequired()` and `removeWhenFarAway` returning false.
- Night shelter: vanilla villagers use Brain-based schedules; the Broker uses goal-based AI, so use a simple goal
  (e.g. `MoveTowardsRestrictionGoal` + "seek sky-occluded block near board at night").
