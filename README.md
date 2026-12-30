# Freehold Protocol

The first original campaign pack for **[Starcell Engine](https://github.com/sachamm/starcell-engine)**, focused on the **Insurgent / Freehold Compact** side of an asymmetric galactic uprising.

> **Status:** **Star System Edition — Campaign Data & Visual Polish Pass Complete** (4 playable Tier 1 scenarios including Hard / Very Hard Classic-Format Challenge presets, 10-chapter Guided Tutorial, full tooltips & Field Manual Codex, AI difficulty/personality profiles, procedural soundscape, multi-slot saves, role-filtered post-match replay, upgraded SVGs, Steam Store capsule masters, and Electron desktop packaging via `starcell-engine`). Tier 2 (*Rim Corridor*) and Tier 3 (*Freehold Protocol* Galactic) data and roadmap previews are included. Formal 1,300-pair Arena certification targets live in `tests/balance/*.json`; CI currently executes 5-seed smoke verification across all 7 scenarios.

## Overview

**Freehold Protocol** places you at the head of a fledgling interstellar resistance—operating across Kestrel Reach in the Star System Edition, dispatching covert operatives, shifting planetary loyalties, surviving counter-insurgency sweeps, and igniting open rebellions against the **Sovereign Directorate**, controlled by Starcell Engine's dual-side AI.

Per **Approach #3** ([CLEAN_ROOM_AND_LEGAL.md](docs/CLEAN_ROOM_AND_LEGAL.md)), this repository holds **originally written declarative campaign data, lore, scenarios, Arena benchmark configs, and sanitized artwork**—with **zero executable JS/TS code**. All game mechanics, simulation logic, AI, UI, audio, desktop shell, and validation/packaging CLIs live in [starcell-engine](https://github.com/sachamm/starcell-engine).

## Playable Star System Scenarios & Expansion Roadmap

1. **First Spark (`scn_first_spark`, Tier 1 — Playable, Tutorial Recommended):** 6-turn early uprising in Kestrel Reach (`sys_kestrel_reach`, PDBs 1/0/0 Up, 6 VP). Ideal introduction to movement, PDB detection, dual-lane stacks, opposing search, Action Deck missions, Diplomacy-to-Rebellion combos, and Planet Control Lifecycle.
2. **Kestrel Flashpoint (`scn_kestrel_flashpoint`, Tier 1 — Playable):** 7-turn escalated rematch with Verdigris already in Compact hands, Kestrel Prime fortified to Level 2 Up, scheduled Directorate reinforcements on turns 2/4/6, and a 17 VP threshold.
3. **First Spark Classic (`scn_first_spark_classic`, Tier 1 — Playable) & Kestrel Flashpoint Classic (`scn_kestrel_flashpoint_classic`, Tier 1 — Playable):** Hard / Very Hard Classic-Format Challenge presets featuring austere starting rosters, elite officers, PDB levels (`2/1/0` and `2/1/1` Up), zero starting gear, and steep `12` / `20` VP thresholds on Kestrel Reach's original 3-world / 6-terrain geography and shared 24-item possession catalog.
4. **Rim Corridor (`scn_rim_corridor`, Tier 2 — Preview):** 12-system regional province with hyperjumps, orbital fleets, sovereigns, and relocatable Hidden Command Cell.
5. **Freehold Protocol (`scn_freehold_protocol` & `scn_freehold_protocol_classic`, Tier 3 — Preview):** Full 4-province, 32-system galactic grand campaign with taxation, Strategic Assignments, Planetary Secrets, Galactic Events, Atrocity Protocols, and both relocatable & classic fixed Command Cell presets.

## Playing a Star System operation

Choose **Guided Tutorial** for First Spark or **New Operation** to pick a scenario and faction. The first operation starts with the Compact in space. In Kestrel Flashpoint it already holds Verdigris.

The numbered sectors around each planet match the location rows below it. In **Deploy**, select a force and choose a highlighted location to stage it. Military capacity applies separately to each side. Operatives and transports do not use those slots. **Review deployment** returns to your placements before you confirm.

Switch to **Inspect** to explore without moving a force. Use **Roster** to find operatives and **Log** to review events. The reaction badge tells you whether a force can react. **List View** keeps your selection.

The score tracks Compact VP for both seats. Check your briefing for the turn limit and the instant victory conditions. Those objectives differ between operations.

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

- [Campaign Design (Freehold Compact Focus & Locked Scenarios)](docs/CAMPAIGN_DESIGN.md)
- [Clean-Room & Legal Guidelines](docs/CLEAN_ROOM_AND_LEGAL.md)
- [Implementation Plan](docs/IMPLEMENTATION_PLAN.md)
- [Lore Bible & Canonical ID Registry](docs/LORE_BIBLE.md)
- [UI/UX & Visual Design Specification](docs/UI_UX_SPEC.md)
- [Hegemony Campaign Seed](docs/HEGEMONY_CAMPAIGN_SEED.md)
- [Asset Provenance Log](assets/SOURCES.md)
- [Contributing Guidelines](CONTRIBUTING.md)

## Licensing

Copyright (c) 2026 Sacha.

All original campaign data, documentation, lore, and assets in this repository are licensed under the **MIT License** — see [LICENSE](LICENSE) for full terms and [docs/CLEAN_ROOM_AND_LEGAL.md](docs/CLEAN_ROOM_AND_LEGAL.md) for originality and provenance requirements.
