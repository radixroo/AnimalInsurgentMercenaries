# Screen Background Textures

**Task type:** Asset

*Optional for v1.* Paint background sheets for the Board screen and the Job Book screen
([08 — UI](../08-ui.md), [11 — Assets](../11-assets.md#gui-optional-in-v1)). If this task is skipped, the screens fall
back to plain vanilla-style panels and nothing else is blocked.

## Scope

- `src/main/resources/assets/aimmercs/textures/gui/mercenary_board.png` — 256×256 sheet.
- `src/main/resources/assets/aimmercs/textures/gui/job_book.png` — 256×256 sheet (book-like, with tab buttons).

Not covered: the screen code ([05-board-menu-and-screen](05-board-menu-and-screen.md),
[10-job-book-screen](10-job-book-screen.md)).

## Prerequisites

- None.

## Acceptance Criteria

- Both sheets are 256×256 PNGs at the paths above.
- The board sheet follows the layout sketch in [08 — UI](../08-ui.md#board-screen): a title row, six contract rows with
  room for a Cancel button, a contract input slot + wage label + Pin button row, an error line, and the standard
  27 + 9 player inventory slot grid at vanilla 18 px spacing.
- The Job Book sheet has a page area large enough for the Active table and detail panel, and four tab graphics
  (Active, Posted, Settings, History) with a selected and unselected state.
- A short note (in the PR or a comment in the commit) gives the pixel rectangle of every region (panel, slots, tabs) so
  the developer can map them.

## Technical Background

- GUI textures are drawn with `GuiGraphics.blit(texture, x, y, u, v, width, height)`, which samples a region of the
  256×256 sheet; unused areas of the sheet can hold sprites such as tab states.
- Vanilla container screens put the player inventory at 18 px slot spacing with the 3×9 grid above the 1×9 hotbar; the
  slot art must match the slot positions the menu declares.
- Default container screen size is 176×166; larger panels are fine but must fit a 320×240 scaled window.
