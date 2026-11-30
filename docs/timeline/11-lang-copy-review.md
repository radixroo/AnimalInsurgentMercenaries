# Lang Copy Review

**Task type:** Asset

Review and finalize every player-facing string in `assets/aimmercs/lang/en_us.json`. Developers added keys with working
English as they built each feature; this task is the owner's copy pass ([11 — Lang](../11-assets.md#lang-langen_usjson)).

## Scope

- Audit that the file contains every required key: item and block names, entity names
  (`entity.aimmercs.hired_pillager` → "Hired Pillager", …, `entity.aimmercs.hired_vex`, `entity.aimmercs.broker` → "Broker"),
  creative tab title, contract tooltips, all Board and Job Book screen labels, confirmation dialogs, error messages (not
  owner, board full, merc limit reached, not enough currency, unknown player, cannot blacklist yourself, merc is unpaid),
  order names, state names, end reasons, config option names.
- Reword strings for tone and clarity; keep format placeholders (`%s`, `%1$s`) intact.
- Remove unused keys.

Not covered: other languages; code changes (any missing key found is reported back to the owning programming task or fixed
as a one-line addition to the lang file only).

## Prerequisites

- [10-job-book-screen](10-job-book-screen.md)
- [10-mercenary-arrival](10-mercenary-arrival.md)
- [06-pinning-and-cancellation](06-pinning-and-cancellation.md)
- [06-broker-trading](06-broker-trading.md)

## Acceptance Criteria

- Playing through the full loop (craft board → trade → pin → arrival → orders → pay → grace → dismiss/desert) and opening
  every screen, tab, dialog, tooltip and config screen shows no raw translation keys (e.g. `aimmercs.screen.…`).
- The game log shows no "missing translation" warnings for the `aimmercs` namespace.
- `en_us.json` is valid JSON, sorted or grouped by feature, with no duplicate keys.
- The owner signs off on the wording.

## Technical Background

- Keys follow vanilla conventions: `item.aimmercs.<id>`, `block.aimmercs.<id>`, `entity.aimmercs.<id>`,
  `itemGroup.aimmercs`, plus mod-specific keys such as `aimmercs.screen.board.pin`.
- NeoForge config screen labels use `aimmercs.configuration.<key>` (and `.tooltip` variants for descriptions).
- Placeholders are Java `String.format` style; `Component.translatable(key, args...)` fills them.
- Missing keys simply render as the raw key text, so a visual pass through every screen is the reliable check.
