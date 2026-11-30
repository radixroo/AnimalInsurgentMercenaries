# Job Book Screen

**Task type:** Programming

Replace the placeholder Job Book screen with the full four-tab UI — Active, Posted, Settings, History — wired to the
server actions ([08 — UI, Job Book screen](../08-ui.md#job-book-screen)). Completes milestone M6.

## Scope

- `client/JobBookScreen` (plain `Screen`, no slots) using `textures/gui/job_book.png` if present, otherwise a plain
  vanilla-style panel. Header `Mercs: N / 40 (incl. posted)`.
- **Active tab:** ACTIVE and GRACE contracts sorted by time left ascending, scrollable/paginated; columns Name (with
  contract icon), Status (Active / **Unpaid** in red), Time left (`Xd Yh` / "Deserts in Xd Yh"), Order (greyed in grace),
  Location (dimension + xyz + distance if same dimension, or "Location unknown"), Weapon icon (Pillager/Vindicator).
  Detail panel for the selected row: Pay (number field default 1, min 1, total cost and owned currency shown, disabled if
  not enough), order buttons Idle / Follow / Guard (here) / Stay (disabled in grace), Dismiss with confirmation dialog
  ("Dismiss Vindicator #3? Paid time and its weapon will be lost.").
- **Posted tab:** POSTED and EN_ROUTE contracts grouped by board (coords + dimension); name, state, escrow, Cancel with
  confirmation ("Escrow will be refunded; the contract item is not returned.").
- **Settings tab:** 16 dye swatches with the current one highlighted; blacklist list with remove (×) buttons and a name
  field + Add button.
- **History tab:** last `historySize` ended contracts, newest first: name, end reason (Died: <message> / Deserted /
  Dismissed / Cancelled), Minecraft day number, last position. Read-only.
- `ActionResultS2C` errors shown in the screen; the screen updates from pushed snapshots without losing the selected tab
  or row.
- Remove the temporary debug buttons/commands added for actions and dismissal.
- All strings are lang keys.

## Prerequisites

- [08-job-book-server-actions](08-job-book-server-actions.md)
- [09-dismissal](09-dismissal.md)
- [08-grace-effects](08-grace-effects.md)
- [01-screen-background-textures](01-screen-background-textures.md) (optional; falls back to plain panel)

## Acceptance Criteria

- T-BOOK-1, T-BOOK-2, T-BOOK-4 and T-BOOK-5 pass through the UI (no debug commands except for time skips).
- Picking a swatch in Settings stores the company color and highlights it (the visible recolor, T-BOOK-3, is verified in
  [10-mercenary-overlay-layer](10-mercenary-overlay-layer.md)).
- T-LIFE-1 and T-LIFE-2 pass using the Dismiss button and dialog.
- Unpaid rows show in red with "Deserts in …"; their order buttons are disabled; Pay and Dismiss still work.
- Cancelling from the Posted tab refunds escrow and the row disappears.
- The screen is usable at GUI scale 4 on a 1280×720 window and at GUI scale 2 on 1920×1080 (no overlapping widgets).
- With 40 live contracts and 20 history entries the lists scroll and the screen stays responsive.
- Works on a dedicated server; T-MP-5 forged payloads still rejected (server validation unchanged).

## Technical Background

- `Screen` + widgets: `Button.builder(Component, onPress).bounds(x, y, w, h).build()`, `EditBox` for the pay amount and
  blacklist name (`setFilter` to digits for the amount), `addRenderableWidget`. A custom scrollable list can extend
  `ObjectSelectionList` / `AbstractSelectionList`.
- Tabs: vanilla `TabNavigationBar` + `TabManager` (used by the world-creation screen) or simple toggle buttons that
  rebuild widgets with `rebuildWidgets()` / `clearWidgets()`.
- Confirmation dialogs: vanilla `ConfirmScreen(callback, title, message)` returning to the Job Book screen afterwards.
- Rendering items: `guiGraphics.renderItem(stack, x, y)` for contract/weapon icons; red text via `ChatFormatting.RED`
  or an ARGB color in `drawString`.
- `isPauseScreen()` should return false so the singleplayer world keeps ticking (and the clock keeps running) while open.
- Dimension display name: translate `level.dimension().location()` (e.g. a lang key per vanilla dimension with a raw-id
  fallback for modded ones).
