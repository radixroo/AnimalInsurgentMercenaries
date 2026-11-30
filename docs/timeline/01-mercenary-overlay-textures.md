# Mercenary Overlay Textures

**Task type:** Asset

Paint the five grayscale overlay textures that mark a mob as a hired mercenary. At runtime each overlay is tinted with
the owner's company color and drawn over the vanilla texture ([06 — Mercenaries](../06-mercenaries.md#visual-distinction-u55-u56),
[11 — Assets](../11-assets.md#overlay-rules)).

## Scope

Files under `src/main/resources/assets/aimmercs/textures/entity/overlay/`:

| File | Size | UV layout source |
|---|---|---|
| `pillager.png` | 64×64 | `minecraft:textures/entity/illager/pillager.png` |
| `vindicator.png` | 64×64 | `minecraft:textures/entity/illager/vindicator.png` |
| `evoker.png` | 64×64 | `minecraft:textures/entity/illager/evoker.png` |
| `witch.png` | 64×128 | `minecraft:textures/entity/witch.png` |
| `ravager.png` | 128×128 | `minecraft:textures/entity/illager/ravager.png` |

Not covered: the Hired Vex (it has no overlay, P18), merc base textures (vanilla), the overlay render code
([10-mercenary-overlay-layer](10-mercenary-overlay-layer.md)).

## Prerequisites

- None.

## Acceptance Criteria

- Each file has exactly the size and UV layout of the vanilla texture it sits on.
- Fully transparent everywhere except the marking (armband, sash, cloth, etc.).
- Marking pixels are **grayscale only** (white to mid-gray). No colored pixels.
- The marking is placed only on UV regions that exist on the model (it cannot stick out beyond the model surface).
- All five markings share a recognizable motif so the player reads them as "same company".

## Technical Background

- The overlay is rendered by drawing the **same model a second time** with this texture and a color multiplier equal to
  the dye's diffuse color. Pure white shows the exact dye color; gray shows a darker shade; anything colored will be
  multiplied and look wrong.
- Because the second pass reuses the model geometry, transparent pixels simply show the vanilla texture underneath.
- Witch and Ravager do not use the illager layout; their sheets are 64×128 and 128×128 respectively.
- Extract the vanilla textures from the client jar to use as templates; overlay pixels must align 1:1 with the base.
