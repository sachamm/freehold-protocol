# Implementation Plan — Freehold Protocol

This roadmap aligns **Freehold Protocol** content creation with **[Starcell Engine](https://github.com/sachamm/starcell-engine)** milestones under **Approach #3** (clean-room engine + original Rebel-focused campaign pack).

## Phase 0 — Foundations & Worldbuilding (Current)

- [x] Create dedicated campaign repository (`freehold-protocol`) separated from `starcell-engine`.
- [x] Establish MIT license, clean-room/originality policy, `assets/SOURCES.md` provenance log, and starter `campaign.json`.
- [ ] Flesh out `docs/LORE_BIBLE.md`: define the original Rebel coalition, the ruling Hegemony, key border sectors, aesthetic tone, and naming conventions.

## Phase 1 — Scenario 1 Vertical Slice ("First Spark")

Goal: Deliver a small, playable Rebel-vs-Imperial-AI sector as soon as Starcell Engine Phase 1–2 lands.

- [ ] Author 1 starter star sector (`data/galaxy/`) with 4–6 star systems, distinct planetary environs, and travel links.
- [ ] Define core Rebel and Imperial factions (`data/factions/`).
- [ ] Create starter operative roster (`data/characters/`): ~6–8 Rebel operatives and ~4–6 Imperial commanders/agents with original names, roles, and stat profiles.
- [ ] Define core mission types (`data/missions/`): Diplomacy, Intelligence, Sabotage, Recruitment, Rescue, and Strike.
- [ ] Create initial fleet/garrison/detachment templates (`data/units/`) and Scenario 1 setup (`data/scenarios/`).
- [ ] Add basic original SVG/vector icons and sector map layout (`assets/`), logging every file in `assets/SOURCES.md`.

## Phase 2 — Event Decks & Full Mechanics Coverage

Goal: Bring the Rebel experience to life with rich, original asymmetric situations.

- [ ] Write original Rebel and Imperial action/event decks (`data/events/`) using Starcell Engine's declarative effect primitives.
- [ ] Author environ encounter profiles (hazards, local wildlife, native polities, regime checkpoints) in original prose.
- [ ] Validate all files automatically against `starcell-engine/schemas/` in CI.

## Phase 3 — Scenario 2 ("Rim Corridor") & Imperial AI Tuning

Goal: Expand to a full regional province and tune balance against the Imperial AI.

- [ ] Author full province galaxy data (~10–15 systems) and expanded operative/unit rosters.
- [ ] Run headless AI-vs-AI batch simulations via `starcell-engine` to measure Rebel vs. Imperial win rates, secret-base survival times, and mission pacing.
- [ ] Tune mission difficulties, loyalty shift thresholds, and starting force ratios based on simulation telemetry.

## Phase 4 — Scenario 3 ("Freehold Protocol" Full Galaxy) & Polish

Goal: Complete multi-province galactic campaign with full UI artwork and briefings.

- [ ] Author full multi-province galaxy map, complete character roster, and full event decks.
- [ ] Complete original visual pass (galactic map art, operative portraits, faction crests, UI theme) with full provenance tracking in `assets/SOURCES.md`.
- [ ] Run playtesting and fixed-seed balance validation across difficulty levels.

## Phase 5 — Handoff to Empire Campaign

- [ ] Freeze `v1.0.0` of *Freehold Protocol* as the reference Rebel campaign for Starcell Engine.
- [ ] Extract shared lore/setting notes to seed the sibling **Empire-focused campaign** repository.
