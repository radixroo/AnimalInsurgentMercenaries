# Item Textures

**Task type:** Asset

Paint the 16×16 inventory textures for the Job Book and the five contract items ([04 — Items, blocks, tags](../04-items-blocks-tags.md#items),
[11 — Assets](../11-assets.md#items-1616)).

## Scope

Files under `src/main/resources/assets/aimmercs/textures/item/`:

- `job_book.png`
- `pillager_contract.png`
- `vindicator_contract.png`
- `witch_contract.png`
- `evoker_contract.png`
- `ravager_contract.png`

Not covered: item model JSONs (developer, [04-item-tags-and-models](04-item-tags-and-models.md)), the board's item
form (it uses the block model).

## Prerequisites

- None.

## Acceptance Criteria

- Six 16×16 PNGs at the paths above, with transparent backgrounds.
- The five contracts share a common "contract" silhouette but are distinguishable at a glance (the Job Book uses the
  contract icon as the merc type icon in its Active list, [08 — UI](../08-ui.md#tab-1--active)).
- The Job Book is clearly a book and distinct from vanilla books / book and quill.

## Technical Background

- Simple items use an `item/generated` model that maps `layer0` to the texture; the PNG is drawn flat in GUIs and
  extruded in the hand. Transparent pixels are cut out.
- Textures are referenced in models as `aimmercs:item/<name>` (no `textures/` prefix, no `.png`).
- Animated textures (an `.mcmeta` beside the PNG) are possible but not needed for v1.
