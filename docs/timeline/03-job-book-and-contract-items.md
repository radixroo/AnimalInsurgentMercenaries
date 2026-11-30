# Job Book and Contract Items

**Task type:** Programming

Register the Job Book item and the five contract items with their properties and tooltips
([04 — Items, blocks, tags](../04-items-blocks-tags.md#items)).

## Scope

- `item/ContractItem` (one class, parameterised by `MercType`) and five registrations: `pillager_contract`,
  `vindicator_contract`, `witch_contract`, `evoker_contract`, `ravager_contract`. Stack size 16 (P25). No data components.
- Tooltip on each contract: merc type and the current per-term wage read from the (synced) server config.
- `item/JobBookItem`: stack size 1. Right-click air or block calls a hook that, for now, does nothing (the screen is opened
  in [05-job-book-snapshot](05-job-book-snapshot.md)).
- Contract items do nothing when used on anything.
- Add all six items to the creative tab; switch the tab icon to a contract item.
- Lang entries for the six item names and the tooltip strings.

Not covered: item model JSONs and tags ([04-item-tags-and-models](04-item-tags-and-models.md)); Broker trades
([06-broker-trading](06-broker-trading.md)); the board item ([04-mercenary-board-block](04-mercenary-board-block.md)).

## Prerequisites

- [02-registry-scaffolding](02-registry-scaffolding.md)
- [02-server-config](02-server-config.md)
- [01-item-textures](01-item-textures.md)

## Acceptance Criteria

- All six items appear in the mod's creative tab with correct names.
- Contracts stack to 16; the Job Book does not stack.
- Hovering a Vindicator Contract shows "Vindicator" and "Wage: 4 emeralds per term" (wording may differ); changing
  `wages.vindicator` in the server config and reloading changes the tooltip on the client.
- Using a contract or Job Book on air, blocks and entities has no effect and does not error.
- Contracts and the Job Book have no crafting recipe and appear in no loot tables.

## Technical Background

- `DeferredRegister.Items#registerItem(name, ContractItem::new, new Item.Properties().stacksTo(16))` or
  `register(name, () -> new ContractItem(type, props))`.
- Tooltips: override `appendHoverText(ItemStack, Item.TooltipContext, List<Component>, TooltipFlag)` (1.21 signature).
  It runs on the client; SERVER config values are available there only while connected to a world, so guard for the
  unloaded case (e.g. title screen, JEI-style item lists) and fall back to omitting the wage line.
- Use: override `use(Level, Player, InteractionHand)` returning `InteractionResultHolder`; for "right-click a block" also
  override `useOn(UseOnContext)` and route to the same logic, otherwise clicking a block won't trigger `use`.
- Currency name in the tooltip should come from the first entry of `#aimmercs:merc_currency` once that tag exists, not a
  hard-coded "emeralds".
