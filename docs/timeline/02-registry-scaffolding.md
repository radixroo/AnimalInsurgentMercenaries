# Registry Scaffolding

**Task type:** Programming

Create the empty registration skeleton every content task plugs into: the `registry/` classes with their
`DeferredRegister`s, the mod's creative tab, and the `ModTags` key holder
([09 — Technical architecture](../09-technical-architecture.md#package-layout-comaradixrooaimmercs)).

## Scope

- `registry/ModItems`, `ModBlocks`, `ModBlockEntities`, `ModEntities`, `ModMenus`, `ModCreativeTabs`, `ModTags`, each with
  its `DeferredRegister`, all registered to the mod bus from `AimMercs`.
- The "Animal Insurgent Mercenaries" creative tab (title translation key, temporary icon such as a vanilla emerald until
  the contract items exist). Its `displayItems` lists everything later tasks register (tasks add their own entries).
- `ModTags`: `TagKey` constants for every tag in [04 — Items, blocks, tags](../04-items-blocks-tags.md#tags):
  item tags `merc_currency`, `pillager_weapons`, `vindicator_weapons`, `contracts`; entity type tags `mercenaries`,
  `merc_never_target`, `merc_always_target`, `melee_avoid`.
- Package skeleton from doc 09 (empty packages are fine; no placeholder classes needed).

Not covered: the actual items, blocks, entities or tag JSON files.

## Prerequisites

- [01-project-setup](01-project-setup.md)

## Acceptance Criteria

- The game launches with the empty creative tab visible and titled via a lang key.
- All `DeferredRegister`s are registered exactly once to the mod event bus.
- Every tag listed above has a `TagKey` constant in `ModTags` using the `aimmercs` namespace.

## Technical Background

- NeoForge 21.1 registration: `DeferredRegister.createItems(MODID)`, `DeferredRegister.createBlocks(MODID)`, and
  `DeferredRegister.create(Registries.BLOCK_ENTITY_TYPE | ENTITY_TYPE | MENU | CREATIVE_MODE_TAB, MODID)`. Each is
  attached with `register(modEventBus)` in the mod constructor.
- Creative tab: `CreativeModeTab.builder().title(Component.translatable("itemGroup.aimmercs")).icon(() -> ...)
  .displayItems((params, output) -> output.accept(...)).build()`.
- Tag keys: `TagKey.create(Registries.ITEM, ResourceLocation.fromNamespaceAndPath(MODID, "merc_currency"))` and
  `TagKey.create(Registries.ENTITY_TYPE, ...)`. Checks use `stack.is(tagKey)` and `entity.getType().is(tagKey)`.
- 1.21 renamed data folders to singular: tag files live in `data/aimmercs/tags/item/` and `data/aimmercs/tags/entity_type/`.
