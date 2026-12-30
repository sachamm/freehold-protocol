# data/possessions

Original operative equipment, covert devices, specialist companions, and personal transports conforming to `starcell-engine`'s schema `0.2.0` (`possessions.schema.json`). `paths.possessions` is active in `campaign.json`.

## Live Structure (`possessions.json`)

- **`possessions` (24 entries):** Each item defines `classificationByProfile` (`faq` and `as_printed` profiles distinguishing `kind`, `countsAsPassenger`, `countsForHidingPenalty`, and `maxPerOperative`), `lifecycleMode`, optional damage/repair flags, and declarative `modes` (`trigger`, `activationWindows`, `when`, `durability`, and `effects`).
  - Weapons (`kind: "weapon"`): 8 items.
  - Objects (`kind: "object"` under `faq`): 11 items. `pos_orbital_relay_slate` uses `kind: "object"` under `faq` and `kind: "companion"` under `as_printed`.
  - Companions (`kind: "companion"`): 5 items (`countsAsPassenger: true`, `countsForHidingPenalty: false`, `maxPerOperative: 1`).
- **`transports` (8 entries):** 4 Freehold Compact and 4 Sovereign Directorate personal/pooled craft defining `maneuver`, `passengers`, `shields`, `offense`, `ownerOperativeId` / `exclusivePilotId`, `factionRestricted`, `nonRepairable`, and `genericHegemonyPool`.

All entries use Starcell Engine's closed declarative primitives with zero embedded code.
