# Hired Witch

**Task type:** Programming

Add the Hired Witch with ally-support potion throwing ([06 — Witch](../06-mercenaries.md#witch-u53), U53, P30). Part of
milestone M4.

## Scope

- `HiredWitch extends Witch` (`aimmercs:hired_witch`) with every framework override, orders, factions and targeting; no
  gear; no stock weapon.
- Replace vanilla witch target goals (which heal raiders and attack players) with the merc targeting goals.
- Support goal: if the owner or one of the owner's mercs within 16 blocks is below `behavior.witchSupportHealthFraction`
  of max health, throw splash Healing (target health ≤ 4) else Regeneration at it; cooldown
  `behavior.witchSupportCooldownTicks`. Support takes priority over attacking.
- Attack: vanilla harmful potion choice (Harming, Poison, Slowness, Weakness) at the current enemy; never chooses the
  healing branch for raiders (V12).
- Self-drinking potions as vanilla.
- Renderer (`WitchRenderer` based), spawn egg, lang name, add to `#aimmercs:mercenaries`, `MercType.WITCH` mapping.

## Prerequisites

- [08-mercenary-targeting](08-mercenary-targeting.md)
- [07-mercenary-factions](07-mercenary-factions.md)
- [07-mercenary-orders](07-mercenary-orders.md)

## Acceptance Criteria

- T-TYPE-2: owner at half health near a Witch merc → the Witch throws Healing/Regeneration at the owner.
- A damaged allied Vindicator merc gets healed; a damaged wild Pillager does not (it gets attacked).
- Support throws respect the configured cooldown and health fraction.
- Harmful splash can still catch allies (friendly fire on).
- M3 tests pass for the Witch: T-ORDER-1..6, T-TARGET-1..2, T-FACTION-1..4.

## Technical Background

- Vanilla `Witch#performRangedAttack(LivingEntity, float)` picks the potion: it heals/regenerates `Raider` targets and
  uses harmful potions otherwise. Override it to branch on "is this an ally I'm supporting" instead of `instanceof Raider`.
- Vanilla witch target goals: `NearestHealableRaiderTargetGoal` and `NearestAttackableWitchTargetGoal` — remove both.
- Building a thrown potion: `new ThrownPotion(level, this)`, `setItem(PotionContents.createItemStack(Items.SPLASH_POTION, Potions.HEALING))`,
  aim with `shoot(dx, dy + dist * 0.2, dz, 0.75F, 8.0F)` as in vanilla.
- `Witch` extends `Raider`, not `AbstractIllager`; alliance handling from the factions task must cover `Raider` as well.
- The ranged attack goal targets `getTarget()`; a support throw can temporarily aim at the ally without changing the
  combat target, or run as its own goal calling the throw directly.
