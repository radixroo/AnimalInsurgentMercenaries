# 11 — Assets to supply

The project owner provides all art (U57). Paths are under `src/main/resources/assets/aimmercs/`.
Until art exists, the developer uses clearly marked placeholders (e.g. magenta/black squares or recolored vanilla) at the
same paths so the art can be dropped in without code changes.

## Entity textures
| File | Size | Notes |
|---|---|---|
| `textures/entity/broker.png` | 64×64 | Uses the vanilla illager UV layout (same as `pillager.png` / `vindicator.png`). |
| `textures/entity/overlay/pillager.png` | 64×64 | Overlay, illager UV layout. |
| `textures/entity/overlay/vindicator.png` | 64×64 | Overlay, illager UV layout. |
| `textures/entity/overlay/evoker.png` | 64×64 | Overlay, illager UV layout. |
| `textures/entity/overlay/witch.png` | 64×128 | Overlay, witch UV layout (same as vanilla `witch.png`). |
| `textures/entity/overlay/ravager.png` | 128×128 | Overlay, ravager UV layout (same as vanilla `ravager.png`). |

### Overlay rules
- Same UV layout and size as the vanilla texture it sits on; open `minecraft:textures/entity/illager/pillager.png` etc.
  as a template.
- **Fully transparent everywhere except the marking** (armband, sash, cloth, etc.).
- The marking must be **grayscale** (white to mid-gray). The game multiplies it by the company color, so pure white
  shows the exact dye color and gray shows a darker shade. Colored pixels will tint incorrectly.
- Overlay is drawn on the same model as the base, so it can't stick out beyond the model's surface.

## Block
| File | Notes |
|---|---|
| `textures/block/mercenary_board.png` | 16×16 (or 32×32 etc.) — face texture(s); add more files if the model needs them (e.g. `mercenary_board_side.png`). |
| `models/block/mercenary_board.json` | Block model (Blockbench export is fine). Horizontal-facing; blockstate rotates it. |
| `blockstates/mercenary_board.json` | Four `facing` variants (developer can write this). |

## Items (16×16)
| File |
|---|
| `textures/item/job_book.png` |
| `textures/item/pillager_contract.png` |
| `textures/item/vindicator_contract.png` |
| `textures/item/witch_contract.png` |
| `textures/item/evoker_contract.png` |
| `textures/item/ravager_contract.png` |

Item model JSONs (`models/item/*.json`) are simple `item/generated` models the developer writes or datagens.
The board's item model points to the block model.

## GUI (optional in v1)
| File | Size | Notes |
|---|---|---|
| `textures/gui/mercenary_board.png` | 256×256 sheet | Background for the Board screen (layout in 08). |
| `textures/gui/job_book.png` | 256×256 sheet | Background for the Job Book (book-like, with tab buttons). |

If not supplied, screens use plain vanilla-style panels.

## Not needed
- Merc base textures: mercs use vanilla textures.
- Hired Vex: vanilla vex texture, no overlay (P18).
- Sounds: vanilla sounds only in v1.

## Lang (`lang/en_us.json`)
Developer writes it; owner may reword. Must contain: item and block names, entity names (`entity.aimmercs.hired_pillager`
→ "Hired Pillager", …, `entity.aimmercs.broker` → "Broker"), creative tab title, all screen labels, error messages
(not owner, board full, merc limit reached, not enough currency, unknown player, cannot blacklist yourself, merc is
unpaid), order names, state names, end reasons, config option names.
