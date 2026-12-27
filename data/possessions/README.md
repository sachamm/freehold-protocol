# data/possessions

Original operative equipment, covert devices, specialist companions, and personal transports conforming to `starcell-engine`'s `possessions.schema.json` contract.

## Planned Possession Categories

- **Weapons (`category: "weapon"`):** Original sidearms, tactical ordnance, and combat-modifier gear.
- **Objects (`category: "object"`):** Original covert tools, stealth dampeners, defense-base disruptors, and **orbital-intelligence devices** (represented authoritatively as `category: "object"` with `orbitalSecretDetection: true`).
- **Companions (`category: "companion"`):** Original specialist allies and autonomous aides. Companions are excluded from hiding-group size (`countsTowardHidingGroup: false` by default) while still counting toward transport passenger capacity (`countsTowardPassengerCapacity: true`).
- **Personal Transports (`category: "transport"`):** Original covert couriers, blockade runners, and command shuttles defining `transportStats` (`maneuver`, `shields`, `offense`, `passengerCapacity`, `pilotingRequirement`, `factionRestricted`, `genericHegemonyPool`).

All possession entries use Starcell Engine's closed declarative schema primitives (`lifecycleMode`, `passiveModifiers`, and `activatedAbility` `EffectBlock`), with runtime custody (`owned`, `confiscated`, `dropped`, `in_pool`) tracked by the engine.

## Manifest Upgrade Hook (`paths.possessions`)

`starcell-engine`'s currently pinned `main` commit (`1c30961b6efcc6d2965cd1e81781ffe475c2b7d7`, `schemaVersion: "0.1.0"`) enforces `paths.additionalProperties: false` in `schemas/campaign-manifest.schema.json` and does not yet accept `paths.possessions`.

To keep `campaign.json` 100% valid against the live pinned engine validator:

- `campaign.json` currently stays on `schemaVersion: "0.1.0"` **without** `paths.possessions`.
- Once `starcell-engine` merges **ADR 0003 (Decision D8)** or the **`schemaVersion: "0.2.0"`** schema update to `main` and `starcell-engine.lock.json` is re-pinned, add `"possessions": "data/possessions"` to `campaign.json`'s `paths` object alongside the Scenario 1 possession definitions.
