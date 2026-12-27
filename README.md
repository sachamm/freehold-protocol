# Freehold Protocol

The first original campaign pack for **[Starcell Engine](https://github.com/sachamm/starcell-engine)**, focused on the **Insurgent / Freehold Compact** side of an asymmetric galactic uprising.

> **Status:** Phase 0 lore, governance, and CI foundation. No playable build released yet.

## Overview

**Freehold Protocol** places you at the head of a fledgling interstellar resistance—operating from a hidden Command Cell, dispatching covert operatives across hostile star systems, flipping planetary loyalties, surviving counter-insurgency sweeps, and building enough momentum to topple the **Sovereign Directorate**, controlled by Starcell Engine's Hegemony AI.

Per **Approach #3** ([CLEAN_ROOM_AND_LEGAL.md](docs/CLEAN_ROOM_AND_LEGAL.md)), this repository holds **strictly 100% original declarative campaign data, lore, scenarios, Arena benchmark configs, and sanitized artwork**—with **zero executable JS/TS code**. All game mechanics, simulation logic, AI, UI, and validation/linting/provenance/Arena CLIs live in [starcell-engine](https://github.com/sachamm/starcell-engine) and are invoked via CI using `starcell-engine.lock.json`.

*(A separate future sibling campaign repository is seeded in [docs/HEGEMONY_CAMPAIGN_SEED.md](docs/HEGEMONY_CAMPAIGN_SEED.md) for the **Hegemony / Sovereign Directorate** player perspective on the same Starcell Engine contract.)*

## Scenario Ladder (Locked to Starcell Engine Tiers)

1. **Scenario 1 — "First Spark"** (`star_system`, Tier 1, `hqMode: "disabled"`): 1 active 3-planet star system (`sys_kestrel_reach`, set within the 5-system Kestrel Marches lore sector).
2. **Scenario 2 — "Rim Corridor"** (`province`, Tier 2, `hqMode: "relocatable_extension"`): 1 full 12-system regional province (`prov_rim_corridor`) with orbital fleets, star-faring polities, regional sovereigns, and relocatable Hidden HQ.
3. **Scenario 3 — "Freehold Protocol"** (`galactic`, Tier 3, `hqMode: "relocatable_extension"` default & `"fixed_baseline"` preset): Full 4-province, 32-system galaxy with complete rosters, planetary secrets, Galactic Events, Strategic Assignments, and galactic victory conditions.

## Repository Structure

```text
freehold-protocol/
├── campaign.json                   # Campaign manifest (upgraded to schemaVersion 0.2.0 with data/possessions/)
├── starcell-engine.lock.json       # Pinned starcell-engine version/commit for CI CLIs
├── docs/
│   ├── CAMPAIGN_DESIGN.md          # Freehold Compact focus, locked Tier 1–3 scenarios, sibling campaign link
│   ├── CLEAN_ROOM_AND_LEGAL.md     # Originality & IP rules, asset provenance, MIT license scope
│   ├── HEGEMONY_CAMPAIGN_SEED.md   # Shared-universe handoff seed for the future Hegemony campaign
│   ├── IMPLEMENTATION_PLAN.md      # Synchronized cross-repo implementation and verification roadmap
│   └── LORE_BIBLE.md               # Canonical universe guide & lowercase snake_case ID registry
├── data/
│   ├── galaxy/                     # Provinces, star systems, planets, environs, jump corridors
│   ├── factions/                   # Freehold Compact (insurgent) & Sovereign Directorate (hegemony)
│   ├── characters/                 # Operatives, Directorate commanders/agents, regional sovereigns
│   ├── possessions/                # Weapons, objects, companions, personal transports (schema 0.2.0 hook)
│   ├── missions/                   # Declarative covert, diplomatic, sabotage, intel, and rescue missions
│   ├── events/                     # Action Deck, Galactic Events, Planetary Secrets, creatures & populace
│   ├── units/                      # Fleets, garrisons, detachments, ambush squads, atrocity units
│   └── scenarios/                  # First Spark (T1), Rim Corridor (T2), Freehold Protocol (T3)
├── assets/
│   ├── SOURCES.md                  # Mandatory provenance record for every media asset
│   ├── maps/
│   ├── portraits/
│   ├── icons/
│   └── ui/
├── tests/                          # Declarative JSON Arena benchmark configs (tests/balance/*.json)
└── scripts/                        # Documentation only (zero executable scripts; CLIs owned by starcell-engine)
```

## Validation & Tooling

All validation, clean-room scanning, asset provenance checks, SVG sanitization, deck-balance linting, and headless Arena balance runs are owned by **[starcell-engine](https://github.com/sachamm/starcell-engine)** (`validate-campaign`, `check-clean-room --mode campaign`, `check-provenance`, `sanitize-svg`, `check-deck-balance`, `run-arena`) and executed in CI against the pinned engine commit in `starcell-engine.lock.json`.

## Documentation

- [Campaign Design (Freehold Compact Focus & Locked Scenarios)](docs/CAMPAIGN_DESIGN.md)
- [Clean-Room & Legal Guidelines](docs/CLEAN_ROOM_AND_LEGAL.md)
- [Implementation Plan](docs/IMPLEMENTATION_PLAN.md)
- [Lore Bible & Canonical ID Registry](docs/LORE_BIBLE.md)
- [Hegemony Campaign Seed](docs/HEGEMONY_CAMPAIGN_SEED.md)
- [Asset Provenance Log](assets/SOURCES.md)
- [Contributing Guidelines](CONTRIBUTING.md)

## Licensing

Copyright (c) 2026 Sacha.

All original campaign data, documentation, lore, and assets in this repository are licensed under the **MIT License** — see [LICENSE](LICENSE) for full terms and [docs/CLEAN_ROOM_AND_LEGAL.md](docs/CLEAN_ROOM_AND_LEGAL.md) for originality and provenance requirements.
