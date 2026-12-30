# Freehold Protocol

The first original Star System campaign pack for **[Starcell Engine](https://github.com/sachamm/starcell-engine)**, focused on the **Insurgent / Freehold Compact** side of an asymmetric three-world uprising in **Kestrel Reach**.

> **Status:** **Star System Edition** — 3 playable Star System scenarios (*First Spark*, *Kestrel Flashpoint*, and the Hard Classic-Format Challenge *First Spark (Classic)*), 10-chapter Guided Tutorial, full tooltips & Field Manual Codex, AI difficulty/personality profiles, procedural soundscape, multi-slot saves, role-filtered post-match replay, sanitized SVGs, Steam Store capsule masters, and Electron desktop packaging via `starcell-engine`. Formal 1,300-pair Arena certification targets live in `tests/balance/*.json`; CI executes 5-seed headless smoke checks across all 3 scenarios. Multi-tier (Province / Galactic) expansion prototypes are archived separately on local branch `archive/full-3-tier-campaign`.

## Overview

**Freehold Protocol** places you at the head of a fledgling resistance cell across Kestrel Reach (`sys_kestrel_reach`)—dispatching covert operatives, shifting planetary loyalties, surviving counter-insurgency sweeps, and igniting open rebellions against the **Sovereign Directorate**, controlled by Starcell Engine's dual-side AI.

Per **Approach #3** ([CLEAN_ROOM_AND_LEGAL.md](docs/CLEAN_ROOM_AND_LEGAL.md)), this repository holds **originally written declarative campaign data, lore, scenarios, Arena benchmark configs, and sanitized artwork**—with **zero executable JS/TS code**. All game mechanics, simulation logic, AI, UI, audio, desktop shell, and validation/packaging CLIs live in [starcell-engine](https://github.com/sachamm/starcell-engine).

## Playable Star System Scenarios

1. **First Spark (`scn_first_spark`, Tutorial Recommended):** 6-turn early uprising in Kestrel Reach (`sys_kestrel_reach`, PDBs 1/0/0 Up, 6 VP threshold). Introduces movement, PDB detection, dual-lane stacks, opposing search, Action Deck missions, Diplomacy-to-Rebellion combos, and Planet Control Lifecycle.
2. **Kestrel Flashpoint (`scn_kestrel_flashpoint`):** 7-turn escalated rematch with Verdigris already under Compact control, Kestrel Prime fortified to Level 2 Up, scheduled Directorate reinforcements on turns 2/4/6 (swapped to a Patrol Corvette on even turns if a base is repaired), and a 17 VP threshold.
3. **First Spark (Classic) (`scn_first_spark_classic`):** Hard Classic-Format Challenge preset featuring 3 Compact operatives aboard *Salt Needle*, zero starting gear, an elite Directorate officer (*Captain Drake*), PDB levels 2/1/0 Up, loyalties 0/+1/+2, Line Regiment rebellion reinforcements, and a 12 VP threshold (with instant control of any single world as the primary Compact victory route).

## Playing a Star System Operation

Choose **Guided Tutorial** for First Spark or **New Operation** to pick a scenario and faction. In First Spark and First Spark (Classic), the Compact starts in space; in Kestrel Flashpoint it already holds Verdigris.

The numbered sectors around each planet match the location rows below it. In **Deploy**, select a force and choose a highlighted location to stage it. Military capacity applies separately to each side. Operatives and transports do not use those slots. **Review deployment** returns to your placements before you confirm.

Switch to **Inspect** to explore without moving a force. Use **Roster** to find operatives and **Log** to review events. The reaction badge tells you whether a force can react. **List View** keeps your selection.

The score tracks Compact VP for both seats. Check your briefing for the turn limit and the instant victory conditions. Those objectives differ between operations.

## Pack Contents

- **1 star system** (`sys_kestrel_reach`), **3 planets**, **9 environs** across all 6 terrain specializations, **3 populace profiles**, **1 unique creature**, and **2 sentry fallbacks**
- **12 characters** (7 Freehold Compact operatives, 5 Sovereign Directorate commanders & agents)
- **15 unit templates** (12 Compact, 3 Directorate)
- **19 mission definitions** covering the 11 Star System mission codes (`A, B, C, D, F, G, I, P, R, S, T`)
- **30 Action Deck cards** (`urban`, `special`, and `wild` sections)
- **24 possessions** (8 weapons, 11 objects, 5 companions) and **8 transports** (4 Compact, 4 Directorate)
- **113 tracked assets** (112 sanitized SVGs + `assets/ui/theme-tokens.json`)

## Building & Packaging via Starcell Engine

From the sibling `starcell-engine` repository:

```bash
# Run interactive dev server with Freehold Protocol loaded
STARCELL_CAMPAIGN_DIR=../freehold-protocol npm run dev:ui

# Build full Steam-ready release bundle (web + Electron desktop shell + Steam VDFs + PNG/ICO capsules + screenshots)
npm run build
node dist/scripts/package-release.js --campaign ../freehold-protocol --out dist/release/freehold-protocol
```

## Documentation

- [Campaign Design (Star System Edition Scope & Scenarios)](docs/CAMPAIGN_DESIGN.md)
- [Clean-Room & Legal Guidelines](docs/CLEAN_ROOM_AND_LEGAL.md)
- [Lore Bible & Canonical ID Registry](docs/LORE_BIBLE.md)
- [Asset Provenance Log](assets/SOURCES.md)
- [Contributing Guidelines](CONTRIBUTING.md)

## Licensing

Copyright (c) 2026 Sacha.

All original campaign data, documentation, lore, and assets in this repository are licensed under the **MIT License** — see [LICENSE](LICENSE) for full terms and [docs/CLEAN_ROOM_AND_LEGAL.md](docs/CLEAN_ROOM_AND_LEGAL.md) for originality and provenance requirements.
