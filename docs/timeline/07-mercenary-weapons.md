# Mercenary Weapons

**Task type:** Programming

Let owners arm Pillager and Vindicator mercs by right-clicking them with a weapon, following the swap/return rules
([06 — Weapons](../06-mercenaries.md#weapons-u49-u50-u51-u52)).

## Scope

- Owner right-click (not shift) on a Pillager merc with an item in `#aimmercs:pillager_weapons`, or on a Vindicator merc
  with an item in `#aimmercs:vindicator_weapons`:
  1. Current main-hand item player-given (`givenWeapon`) → return to owner (inventory, or drop at owner's feet if full).
  2. Current item is the stock weapon → delete it.
  3. Move one of the held item (with all components) into the merc's main hand; `givenWeapon = true`.
- Wrong item, wrong merc type, or non-owner: nothing happens (falls through to normal interaction).
- Works during GRACE (equipping is not an order).
- Main-hand drop chance stays 0 so the weapon is never dropped on death.
- Main-hand item included in the Job Book snapshot (already a snapshot field; ensure it reflects changes).

## Prerequisites

- [06-mercenary-framework](06-mercenary-framework.md)
- [04-item-tags-and-models](04-item-tags-and-models.md) (weapon tags)

## Acceptance Criteria

- T-GEAR-1: giving a Vindicator merc a diamond sword deletes the stock axe and equips the sword.
- T-GEAR-2: then giving a netherite axe returns the diamond sword to the owner.
- T-GEAR-3: a crossbow on a Vindicator, or a sword on a Pillager, does nothing; the item stays in the player's hand.
- An enchanted crossbow keeps its enchantments on the merc and they take effect when it shoots.
- Creative mode still moves exactly one item; survival removes one from the stack.
- The weapon doesn't lose durability while the merc fights.

## Technical Background

- Hook into the same `mobInteract` override used for order cycling; order cycling requires an empty hand + sneaking, so
  the two never conflict.
- `stack.copyWithCount(1)` keeps data components (enchantments, custom names); `stack.consume(1, player)` handles creative
  mode correctly.
- `setItemSlot(EquipmentSlot.MAINHAND, stack)`; `setDropChance(EquipmentSlot.MAINHAND, 0f)`.
- Vanilla `RangedCrossbowAttackGoal` and `Pillager#performRangedAttack` require the held item to be a `CrossbowItem`;
  a non-crossbow added to the tag by a datapack would leave the Pillager unable to attack — acceptable but worth a log
  warning.
- Mobs don't damage held weapons in vanilla (`hurtAndBreak` is only called for players' items on attack), so no extra
  handling is required — verify.
