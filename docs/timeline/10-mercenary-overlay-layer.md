# Mercenary Overlay Layer

**Task type:** Programming

Render the company-color overlay on all five merc types ([06 — Visual distinction](../06-mercenaries.md#visual-distinction-u55-u56),
[09 — Rendering](../09-technical-architecture.md#rendering), U55, U56). Part of milestone M8.

## Scope

- `client/MercOverlayLayer`: a `RenderLayer` that renders the parent model again with
  `textures/entity/overlay/<type>.png`, tinted by the merc's synced `companyColor` dye.
- Added to the Pillager, Vindicator, Evoker, Witch and Ravager merc renderers (not the Hired Vex).
- Color changes from the Job Book's Settings action recolor all loaded mercs of that owner immediately (synced data is
  already pushed by [08-job-book-server-actions](08-job-book-server-actions.md)).
- Invisible mercs don't render the overlay.

## Prerequisites

- [09-hired-evoker-and-vex](09-hired-evoker-and-vex.md), [09-hired-witch](09-hired-witch.md),
  [09-hired-ravager](09-hired-ravager.md)
- [08-job-book-server-actions](08-job-book-server-actions.md)
- [01-mercenary-overlay-textures](01-mercenary-overlay-textures.md)

## Acceptance Criteria

- T-VIS-1: one merc of each type, in each of the 16 colors → the overlay is visible and correctly tinted on all five
  types; the Hired Vex has none.
- T-BOOK-3: changing the company color recolors all the owner's loaded mercs instantly; unloaded mercs show the new
  color when they load.
- A player who never set a color sees red overlays.
- No z-fighting or flicker between the base texture and the overlay; the overlay animates with the model (arms, legs,
  Ravager head).

## Technical Background

- `RenderLayer<T, M extends EntityModel<T>>`; implement `render(PoseStack, MultiBufferSource, int packedLight, T entity, ...)`
  and use the parent's model via `getParentModel()`. `RenderLayer.renderColoredCutoutModel(model, texture, poseStack,
  buffer, packedLight, entity, color)` takes an ARGB `int` color in 1.21.
- `DyeColor#getTextureDiffuseColor()` returns the ARGB int used for dye tinting (e.g. sheep wool, collars).
- Vanilla layer example: `WolfCollarLayer` (tinted cutout over the same model).
- Use `RenderType.entityCutoutNoCull(texture)` (or the helper above) so fully transparent pixels are skipped; translucency
  isn't needed for an opaque marking.
- Adding the layer: in the merc renderer's constructor call `addLayer(new MercOverlayLayer<>(this, texture))`. Anonymous
  subclasses of vanilla renderers can call the protected `addLayer`.
- The Witch model renders a held item and nose separately; the overlay only covers what the shared model draws.
