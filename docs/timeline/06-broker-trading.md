# Broker Trading

**Task type:** Programming

Let the board's owner trade with its Broker using the standard merchant screen, with offers and level built from the
owner's per-player broker XP ([05 — Trading](../05-broker.md#trading), U21–U23, P5).

## Scope

- `entity/broker/BrokerTrades`: builds `MerchantOffers` for a given XP from config prices/XP (`broker.price*`, `broker.xp*`,
  price item `broker.priceItem`), unlocking per the ladder: Novice (Job Book, Pillager), Apprentice 10 (Vindicator),
  Journeyman 70 (Witch), Expert 150 (Evoker), Master 250 (Ravager). Higher levels keep lower offers.
- Interaction: board owner → open trading with offers for that player's XP and the matching level/progress bar.
  Anyone else → head shake + villager "no" sound, no screen. Brokers whose board has no owner refuse everyone.
- On purchase: add the offer's XP to the player's `brokerXp` via `ContractService`; if the level increases, rebuild offers
  immediately and play vanilla level-up particles/sound (no delayed level-up).
- Offers have unlimited uses, never lock or restock, no demand/reputation price changes.
- Only one trading player at a time (vanilla `AbstractVillager` behavior).

## Prerequisites

- [05-broker-spawning-and-lifecycle](05-broker-spawning-and-lifecycle.md) (Broker knows its board and owner)
- [03-job-book-and-contract-items](03-job-book-and-contract-items.md)
- [04-contract-service](04-contract-service.md)
- [05-debug-commands](05-debug-commands.md) (`brokerxp` for testing)

## Acceptance Criteria

- T-BROKER-1: Novice owner sees Job Book (5) and Pillager Contract (2).
- T-BROKER-2: buying 2 Pillager Contracts reaches Apprentice and the Vindicator Contract appears without reopening.
- T-BROKER-3: a non-owner gets a head shake and no screen.
- T-BROKER-4: after the Broker dies and respawns, the owner's level is unchanged.
- T-BROKER-5: a Broker at a second board of the same owner shows the same level.
- `/aimmercs brokerxp <p> 250` shows all five contracts; offers never show as locked after many purchases.
- Changing `broker.priceVindicatorContract` changes the price next time the screen opens.

## Technical Background

- `MerchantOffer(ItemCost cost, Optional<ItemCost> costB, ItemStack result, int uses, int maxUses, int xp, float priceMultiplier)`
  (1.21 `ItemCost` record). Use `maxUses = Integer.MAX_VALUE` and `priceMultiplier = 0`.
- Prices are capped at 64 because an `ItemCost` is a single stack.
- Opening: `setTradingPlayer(player)` then `openTradingScreen(player, getDisplayName(), level)`; the client progress bar
  is driven by the values sent in `ClientboundMerchantOffersPacket` (level, `getVillagerXp()`, `showProgressBar()`).
  Override `getVillagerXp()` to return the **current trading player's** XP and `showProgressBar()` → true.
- Vanilla level thresholds: `VillagerData.getMinXpPerLevel(level)` / `getMaxXpPerLevel(level)` (0/10/70/150/250).
- `notifyTrade(MerchantOffer)` / `rewardTradeXp(MerchantOffer)` run on purchase; vanilla villager level-up is delayed via
  `increaseProfessionLevelOnUpdate` — do the level-up immediately instead and resend offers
  (`player.sendMerchantOffers(containerId, offers, level, xp, true, false)`).
- Head shake: `setUnhappyCounter(40)` + `SoundEvents.VILLAGER_NO` (the counter is synced; `BrokerModel` animates it).
- Level-up effect: `ParticleTypes.HAPPY_VILLAGER` and `SoundEvents.VILLAGER_YES` / the vanilla level-up sound.
