# Broker Texture

**Task type:** Asset

Paint the Broker's entity skin. The Broker is a neutral, illager-looking trader ([05 — Broker](../05-broker.md)); it
must read as an illager at a glance while being clearly distinct from wild Pillagers, Vindicators and Evokers.

## Scope

- One file: `src/main/resources/assets/aimmercs/textures/entity/broker.png`.
- Covers only the base skin. No overlay, no item textures, no model changes (the Broker reuses vanilla illager geometry).

## Prerequisites

- None.

## Acceptance Criteria

- 64×64 PNG using the **vanilla illager UV layout** (the same layout as `minecraft:textures/entity/illager/pillager.png`
  and `vindicator.png`).
- Every UV region used by the illager model (head, nose, body, crossed arms, legs, and the jacket/robe layer) is painted;
  unused regions may stay transparent.
- Visually distinct from all wild illagers (e.g. merchant/clerk styling) and does not include company-color markings
  (the Broker is not a merc).
- Committed at the exact path above so code can load it without changes.

## Technical Background

- Vanilla illager skins live in the client jar under `assets/minecraft/textures/entity/illager/`. Extract one (from the
  Gradle cache or a vanilla jar) to use as a UV template.
- The Broker renders with `IllagerModel`'s layer definition (`IllagerModel.createBodyLayer()`), so the texture must line
  up with that model's box UVs exactly; the "arms crossed" pose uses the crossed-arms region of the sheet.
- Entity textures are referenced in code as `ResourceLocation.fromNamespaceAndPath("aimmercs", "textures/entity/broker.png")`.
- A Blockbench "Minecraft Java – Entity" project importing the vanilla illager model is a convenient way to paint and
  preview against the real geometry.
