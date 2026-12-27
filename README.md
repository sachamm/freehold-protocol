# Freehold Protocol

The first original campaign pack for **[Starcell Engine](https://github.com/sachamm/starcell-engine)**, focused on the **Rebel / Insurgent** side of an asymmetric galactic uprising.

> **Status:** Initial campaign scaffold & design structure. No playable build released yet.

## Overview

**Freehold Protocol** places you at the head of a fledgling interstellar resistance—operating from a hidden secret base, dispatching covert operatives across hostile star sectors, flipping planetary loyalties, surviving counter-insurgency sweeps, and building enough momentum to topple a sprawling galactic regime controlled by Starcell Engine's Imperial AI.

This repository holds **100% original campaign data, lore, scenarios, and artwork**. All game mechanics, simulation logic, and AI live separately in [starcell-engine](https://github.com/sachamm/starcell-engine).

*(A separate future campaign repository is planned for the **Empire / Hegemony** player perspective, running on the same Starcell Engine.)*

## Repository Structure

```text
freehold-protocol/
├── campaign.json                   # Campaign manifest matching Starcell Engine schema
├── docs/
│   ├── CAMPAIGN_DESIGN.md          # Rebel-side campaign focus, tiered scenarios, future Empire campaign link
│   ├── CLEAN_ROOM_AND_LEGAL.md     # Originality & IP rules, asset provenance, MIT license scope
│   ├── IMPLEMENTATION_PLAN.md      # Phased content, scenario, and AI-balance roadmap
│   └── LORE_BIBLE.md               # Original universe guide: factions, sectors, tone, naming rules
├── data/
│   ├── galaxy/                     # Provinces, star systems, planets, environs, travel lanes
│   ├── factions/                   # Rebel coalition & Imperial regime definitions
│   ├── characters/                 # Original insurgent operatives and imperial commanders
│   ├── missions/                   # Covert, diplomatic, sabotage, intel, and rescue missions
│   ├── events/                     # Declarative event/action cards and encounter tables
│   ├── units/                      # Fleets, garrisons, detachments, secret base templates
│   └── scenarios/                  # Starter Sector, Regional Province, and Full Galactic setups
├── assets/
│   ├── SOURCES.md                  # Mandatory provenance record for every media asset
│   ├── maps/
│   ├── portraits/
│   ├── icons/
│   └── ui/
├── tests/                          # Schema validation, referential integrity, balance checks
└── scripts/                        # Campaign linting and packaging helpers
```

## Documentation

- [Campaign Design (Rebel Focus & Tiered Scenarios)](docs/CAMPAIGN_DESIGN.md)
- [Clean-Room & Legal Guidelines](docs/CLEAN_ROOM_AND_LEGAL.md)
- [Implementation Plan](docs/IMPLEMENTATION_PLAN.md)
- [Lore Bible (Starter Template)](docs/LORE_BIBLE.md)
- [Asset Provenance Log](assets/SOURCES.md)
- [Contributing Guidelines](CONTRIBUTING.md)

## Licensing

Copyright (c) 2026 Sacha.

All original campaign data, documentation, lore, and assets in this repository are licensed under the **MIT License** — see [LICENSE](LICENSE) for full terms and [docs/CLEAN_ROOM_AND_LEGAL.md](docs/CLEAN_ROOM_AND_LEGAL.md) for originality and provenance requirements.
