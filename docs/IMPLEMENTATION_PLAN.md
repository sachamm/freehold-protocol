# Master Implementation Plan — Freehold Protocol & Starcell Engine

> **Document Role & Cross-Repo Governance:** This document is the synchronized master roadmap coordinating **Freehold Protocol** (`freehold-protocol`, the original Insurgent-focused campaign pack) with its required capabilities in **[Starcell Engine](https://github.com/sachamm/starcell-engine)** (`starcell-engine`, the clean-room, lore-free, dual-side simulation, rules, AI, and UI engine). Per Approach #3 (`docs/CLEAN_ROOM_AND_LEGAL.md`, `starcell-engine/docs/ADR/0001-clean-room-separation.md`, and `starcell-engine/docs/ADR/0002-typescript-web-pvp-ready-stack.md`), **`starcell-engine/docs/` is the sole normative source of truth** for engine schemas, formal rules specifications (`plans/phase-1-star-system-plan.md`, `RULES_SPEC_T2.md`, `RULES_SPEC_T3.md`, `RULES_SPEC_VARIANTS.md`), requirements inventory, and ADRs; this plan locks the exact cross-repo milestone contract, ownership boundaries, mechanical compliance checklist, Opponent AI architecture, and campaign delivery gates.

---

## 1. Non-Negotiable Rules & Architectural Invariants

Universal invariants (**R1–R6, R8–R10**) hold across every tier, variant, and campaign pack. Mechanical rules invariants (**R7**) are scoped strictly by active `RulesetConfig` profile (`tier` + `variantProfile` + feature flags). Failing any applicable invariant is an automatic release blocker.

| # | Invariant | Owning Repo(s) | Automated Verification Gate |
|---|---|---|---|
| **R1** | **Zero Third-Party IP & Clean-Room Originality:** Zero third-party game titles, franchise names, publisher marks, setting proper nouns, prose, rulebook paraphrases, scans, or ripped assets. All mechanics are specified as original abstract formal systems in generic domain terminology. | Both | Dual-mode `check-clean-room --mode engine\|campaign` CLI with exact repo-relative path-scoped allowlists + pack-generated identifier check + prose/asset audit |
| **R2** | **Strict Repository Ownership (Approach #3):** `freehold-protocol` contains **only** declarative campaign JSON (`campaign.json`, `data/**`), original lore/docs (`docs/**`), original media assets (`assets/**` + `assets/SOURCES.md`), declarative Arena benchmark configs (`tests/balance/*.json`), and thin CI workflow YAML invoking pinned `starcell-engine` CLIs. **All** rules math, simulation code, schema definitions, validation/provenance/sanitization CLIs, Arena runners, UI, and Opponent AI code live exclusively in `starcell-engine`. | Both | Repository boundary CI check (zero runtime/validation JS/TS code in `freehold-protocol`; zero campaign coupling in `starcell-engine` source/schemas/tests/fixtures) |
| **R3** | **Declarative Data & Safe Media Only (Zero Embedded Code):** Campaign missions, events, encounters, possessions, secrets, and victory rules use `starcell-engine`'s closed JSON schema primitives (`effects.schema.json`, `VictoryConditionAST`). No scripts, `eval`, or executable hooks in JSON; SVG assets must pass static sanitization rejecting `<script>`, `on*` handlers, `javascript:` URIs, `<foreignObject>`, and external URLs. | Both | Ajv Draft 2020-12 validation (`additionalProperties: false`) + `sanitize-svg` CLI & loader guard |
| **R4** | **Content-Independent Engine & AI:** `starcell-engine` binds semantically to role tags (`insurgent`, `hegemony`) and typed traits—never to a campaign ID, faction name, planet ID, or operative ID. Shipped AI evaluator weights are trained strictly on synthetic sandboxes. Canonical ordering uses manifest declaration index (public) and first-observed `obsSeq` (hidden)—never entity ID strings. | `starcell-engine` | Synthetic fixtures (`examples/minimal-sandbox/`, `examples/galactic-stress-sandbox/`, `examples/hegemony-default-sandbox/`) + **ID-Renaming Invariance Test** |
| **R5** | **Strict Hidden-Information Barrier (Zero-Cheat AI & UI):** Authoritative `GameState` (including host RNG, authoritative action log, unrevealed hidden HQ, hidden unit strengths, concealed possessions, unrevealed secrets, and deck order) lives exclusively inside `GameHost`. UI and `PlayerAgentV2` access **only** seat-bound `PlayerSession` role-filtered `ObservationBatch` (`ObservationEvent[]` + `ObservedState`) and `enumerateLegal(ObservedState, PublicRules)`. | `starcell-engine` | Generic branded `SimState` + import-isolation lint (`engine/ai` cannot import `LocalGameHost`, `GameState`, or host RNG) + **Reference-Projector Noninterference & 11-Vector Leak-Mutation Suite** |
| **R6** | **PvP-Ready Authoritative Host Boundaries:** Host maintains internal monotonic command revisions for audit/replay while exposing only role-local `obsSeq` and opaque per-prompt `decisionToken`s (plus simultaneous barrier slots) on the public `GameHost` boundary (ADR 0004 amending ADR 0002). Explicit `pendingDecisions` eliminate blocking prompts. Authoritative randomness runs host-side via domain-split 256-bit deterministic PRNG (keyed cryptographic DRBG in `RemoteGameHost` PvP). | `starcell-engine` | Replay determinism hash test + simultaneous commitment concurrency test + `RemoteGameHost` integration test |
| **R7** | **100% Mechanical Ruleset Fidelity Across All 3 Tiers, Errata & Variants:** Complete, formally traced implementation of Star System, Province, and Galactic turn graphs, lookup tables, edge-case rulings, and typed variant toggles via `RulesetConfig`. | `starcell-engine` | Engine-owned **Requirements Inventory & Traceability Matrix** (`100%` requirement coverage + `100%` passing golden phase-trace, positive, negative, boundary, interruption, and replay tests) |
| **R8** | **Deterministic, Host-Isolated AI Execution:** `PlayerAgentV2` draws randomness exclusively from an independently seeded, opaque `AgentRng` (never derived from `matchSeed`), formally separated into two keyed domains: **observation/belief** `H(agentSeed, "belief", eventSeq, sampleIndex)` (forked per individual event `seq` for batch-partition invariance) and **decision** `H(agentSeed, "decide", roleObsSeq, promptOrdinal, sampleIndex)`. Deterministic runs budget strictly by **work units** (`WorkBudget`), never wall-clock timers. Replays apply recorded actions and never re-run AI. | `starcell-engine` | Varying `matchSeed` under identical permitted views yields bit-identical AI output + batch-partition invariance + cross-machine determinism + `fold(observations, decisionRecords)` parity test |
| **R9** | **Machine-Verified Asset Provenance:** Every media file under `assets/**` (including `.svg`, `.png`, `.webp`, fonts, audio; excluding `assets/SOURCES.md`, `assets/**/README.md`, `assets/**/.gitkeep`) is original or licensed under an allowlisted SPDX license (`Original (MIT)`, `MIT`, `CC0-1.0`, `CC-BY-4.0` with attribution) and recorded in `assets/SOURCES.md` with orphan-asset verification. | `freehold-protocol` (verified by `starcell-engine` CLI) | `check-provenance` CLI bijection + SPDX allowlist + reference/doc-only check |
| **R10** | **Dual-Side & Multi-Campaign Symmetry:** While `freehold-protocol` defaults to `insurgent` vs. `hegemony` AI, all schemas, rules, AI planners, and UI HUD layouts treat both roles symmetrically so self-play, PvP, and a future Hegemony-focused sibling campaign require zero engine rewrites. | Both | Dual-side Arena self-play + Phase 5 `examples/hegemony-default-sandbox/` UI/engine verification |

---

## 2. Cross-Repository Architecture, Governance & Data Contract

### 2.1 Explicit Repository Ownership & CI Pinning

| Deliverable Category | Owning Repository | Notes |
|---|---|---|
| Campaign manifest, declarative data (`data/**`), lore (`docs/LORE_BIBLE.md`, `docs/CAMPAIGN_DESIGN.md`), original assets (`assets/**`), `assets/SOURCES.md` | `freehold-protocol` | Strictly data, prose, and sanitized media—zero JS/TS runtime code |
| Declarative balance & scenario Arena benchmark configs (`tests/balance/*.json`) | `freehold-protocol` | Pure JSON parameters consumed by `starcell-engine`'s Arena CLI |
| Thin CI workflow (`.github/workflows/ci.yml`) + pinned engine lock (`starcell-engine.lock.json`) | `freehold-protocol` | Pins exact `starcell-engine` git tag/commit SHA; invokes engine CLIs only (with pack-level `RemoteGameHost` verification planned in Phase 5) |
| Normative rules specs (`docs/RULES_SPEC_*.md`), `REQUIREMENTS_INVENTORY.json`, `OBSERVABILITY_MATRIX.md`, `DATA_CONTRACT.md`, ADRs, JSON Schemas (`schemas/`) | `starcell-engine` | Sole normative source of truth for engine contracts |
| Simulation core, rules engine, forward model, loader, dual-side AI, Web UI (`engine/**`) | `starcell-engine` | Pure strict ESM TypeScript; zero DOM dependencies outside `engine/ui/` |
| Reusable CLI tooling (`validate-campaign`, `check-clean-room`, `check-provenance`, `sanitize-svg`, `check-deck-balance`, `smoke-tiers`, plus planned Phase 3C `run-arena`) & all automated tests | `starcell-engine` | Invoked by both `starcell-engine` CI and `freehold-protocol` CI |

> **Phase 0 Documentation & Governance Sync Gate:** Before writing Phase 1 code or campaign data:
> 1. Update `starcell-engine/docs/DATA_CONTRACT.md` (fixing `defaultPerspective` → `defaultPlayerRole` and adding `data/possessions/` to the directory tree).
> 2. Publish **ADR 0004** in `starcell-engine/docs/ADR/`: schema `0.2.0` (`possessions` path), `ObservationEvent` stream, `PlayerAgentV2` + V1 adapter, `RulesState`/`ChanceSource`, and **formally amending ADR 0002's `GameHost` boundary** from caller-passed `role`/`expectedRevision` to seat-bound `PlayerSession`, role-local `obsSeq` (explicitly removing global `revision` and global `actionCount` from `ObservedState`), and opaque `decisionToken` + simultaneous barrier slots while preserving host-internal monotonic command revisions.
> 3. Publish the initial auditable **`REQUIREMENTS_INVENTORY.json`** (`requirementId`, `profile`, `tier`, `subsystem`, `preconditions`, `transition`, `exceptions`, `observability`, `testIds`, `verificationStatus`) assigning independent IDs to every baseline mechanic, errata correction, FAQ ruling, table correction, and variant amendment (keeping any correspondence to external reference material strictly outside both repositories).
> 4. Synchronize `starcell-engine/docs/IMPLEMENTATION_PLAN.md` and `freehold-protocol`'s `docs/CAMPAIGN_DESIGN.md`, `docs/LORE_BIBLE.md`, `README.md`, `data/scenarios/README.md`, `scripts/README.md`, and `tests/README.md` with the locked Scenario-to-Tier mapping (§2.2) and zero-script repo ownership (§2.1).

### 2.2 Locked Scenario-to-Tier Mapping

| Campaign Scenario | Engine Tier (`RulesetConfig.tier`) | HQ Mode (`RulesetConfig.hqMode`) | Geographic Scope |
|---|---|---|---|
| **Scenario 1 — "First Spark" & "Kestrel Flashpoint" (+ Classic Presets)** | `star_system` (Tier 1) | `disabled` | Authored inside a 4–6 system border sector as Lore background geography; **all 4 Tier 1 scenarios (`scn_first_spark`, `scn_kestrel_flashpoint`, `scn_first_spark_classic`, `scn_kestrel_flashpoint_classic`) play on 1 active star system (`sys_kestrel_reach`) with 3 active planets** (`pln_kestrel_prime`, `pln_verdigris`, `pln_thalassa_iv`) featuring `urban`, `wild`, and `special` environs, defense bases, and loyalty tracks. |
| **Scenario 2 — "Rim Corridor"** | `province` (Tier 2) | `relocatable_extension` | 1 full regional province (10–15 star systems, provincial capital, star-faring polities, regional sovereigns) using full Tier 2 mechanics **plus** the opt-in `relocatable_extension` Hidden HQ module delivered in Milestone 2A. |
| **Scenario 3 — "Freehold Protocol"** | `galactic` (Tier 3) | `relocatable_extension` (campaign default) & `fixed_baseline` (classic preset) | Full multi-province galactic map, complete operative/commander/sovereign rosters, planetary secrets, galactic events, taxation/maintenance, and long-horizon victory conditions. |

### 2.3 Schema `0.2.0` & Complete Declarative Data Contract (`starcell-engine/schemas/`)

> **Shipped `0.2.0` Authoring Note:** The domain summaries below include early Phase 0 design sketches. For exact normative field names when authoring campaign JSON, treat `starcell-engine/schemas/*.schema.json` and the shipped `data/` files as authoritative (e.g., unique creatures and local populace profiles live in `data/galaxy/`; missions use `code`, `role`, `assignPrerequisites`, and `outcomesByLetterCount`; scenarios use `ruleset`, `startingForces`, `victorySchedule`, and `instantVictory`).

**Coordinated `0.1.0` → `0.2.0` Migration Sequence (ADR 0004):**
1. Bump `campaign-manifest.schema.json` to `schemaVersion: "0.2.0"`, adding required `"possessions": "data/possessions"` to `CampaignManifestPaths` (keeping unique creatures and local populace profiles inside `data/galaxy/`, and decks/secrets inside `data/events/`), and harden `engine/loader/manifest.ts` to enforce: (a) supported `schemaVersion`, (b) SemVer `engineVersion` compatibility, (c) on-disk existence of every declared `manifest.paths` directory, and (d) recursive path-containment validation for every data/asset path referenced inside JSON files.
2. Upgrade `examples/minimal-sandbox/` to `0.2.0`, tag `starcell-engine` `v0.2.0-alpha.1`, then pin and upgrade `freehold-protocol/campaign.json` and `README.md`.

**Core Mechanical Lookup Tables Ownership:** Core probability/resolution lookup tables (Detection, Military Combat, Space Combat, Raking, Search, Operative Combat, Hyperjump Drift, Local Populace Attack) are **engine-owned data tables** inside `starcell-engine/engine/rules/tables/` keyed by `RulesetConfig` (with optional typed variant overrides), never ad-hoc campaign scripts.

**Eleven Domain & Shared Draft 2020-12 JSON Schemas (plus `campaign-manifest.schema.json` = 12 total; all object root schemas enforce `additionalProperties: false`, while `common.schema.json` and `effects.schema.json` are `$defs` definition libraries):**

1. **`common.schema.json`:** Shared Draft 2020-12 `$defs` library (`Role`, entity/mission/tier ID patterns, asset-path references, attribute keys, and shared structural primitives imported across domain schemas).
2. **`galaxy.schema.json`:**
   - **Top-Level Strategic Assignments:** `strategicAssignments: [{ id, provinceIds: string[], specialRule? }]` (single source of truth; no per-province duplication).
   - **Population Homeworlds:** `populationHomeworlds: Record<string, string[]>` (explicit star-faring population-to-homeworld mapping, distinct from operative `homePlanetIds`).
   - **Provinces:** `id`, `name`, `capitalPlanetId`, `taxScheduleSlot`, `adjacentProvinceIds`.
   - **Star Systems & Routes:** `id`, `provinceId`, `coordinates: { x, y }`, `spaceRoutes: [{ toSystemId, jumpDistance, hazardModifier }]`, `hqForbidden: boolean`.
   - **Planets:** `id`, `systemId`, `orbitBoxId`, `isProvincialCapital`, `isCentralGovernmentSeat`, `taxValue`, `forcePointValue`, `coupRating`, `starFaringPopulations: string[]`, `loyaltyTrack: { min, max, initial, unrestThreshold, rebellionThreshold }`, `initialPoliticalState` (`hegemony_state` | `in_rebellion` | `insurgent_state` | `rebellion_stopped`), `initialControllingRole` (`hegemony` | `insurgent` | `uncontrolled`), `initialDefenseBase: { level: 0|1|2, posture: "up"|"down" }`, `sovereignId?`, `secretEligible: boolean`, `assetRefs: { mapIcon?, backdrop? }`.
   - **Environs:** `id`, `planetId`, `terrainSpecialization` (6 specialized terrain IDs mapped cleanly to the 3 action-resolution categories `urban` | `wild` | `special`), `size`, `resourceValue`, `hidingCapacity`, `searchModifier`, `combatModifier`, `advancedRecruitmentEligible`, `isHqEligible`, `localPopulaceProfileId`, `uniqueCreatureId?`.
3. **`factions.schema.json`:** Role binding (`insurgent` | `hegemony`), display metadata, resource cap (`hegemony: 99`, `insurgent: 199` in Galactic baseline), taxation/upkeep ruleset hooks, force-pool caps by unit class, starting reserve pools, `assetRefs: { crest, banner, themeTokens }`, and optional declarative `aiPersonalityPresets` (bounded weight-multiplier keys validated against an engine enum—never code).
4. **`characters.schema.json`:** `id`, `role`, `characterClass` (`operative` | `commander` | `sovereign`), `name`, `attributes: { combat, endurance, intelligence, groundLeadership, spaceLeadership, diplomacy, navigation, evasion }` (canonical `AttributeKey` enum), `woundLimit`, `homePlanetIds: string[]`, `royalAffiliationIds: string[]`, `startsInReserve`, `startingPossessionIds`, `sovereignConfig?` (`activationThreshold`, `alignmentEligibility`, `localRecruitmentBonus`, `immobile`), **typed declarative `traitModifiers`** (closed union of engine-executable hooks: mission-category bonus, orbital secret detection, interrogation bonus, medical healing timing, repair bonus, exceptional movement, stealth/evasion modifier), `assetRefs: { portrait, token }`.
5. **`possessions.schema.json`:** `id`, `name`, `category` (`weapon` | `object` | `companion` | `transport` — orbital-intelligence classification selected via `classificationByProfile` under `ruleset.corrections.possessionClassification` (`faq`: `"object"`; `as_printed`: `"companion"`)), `unique`, `acquisitionPool`, `lifecycleMode` (`reusable` | `repairable` | `expended_to_pool` | `permanently_destroyed`; confiscation is tracked separately as runtime custody state `owned | confiscated | dropped | in_pool`), `canBeDamaged`, `nonRepairable: boolean`, `repairCost`, `countsTowardHidingGroup` (default `false` for `companion`), `countsTowardPassengerCapacity` (`true` for `companion`), `orbitalSecretDetection: boolean`, `transportStats?` (`maneuver`, `shields`, `offense`, `passengerCapacity`, `pilotingRequirement`, `factionRestricted`, `genericHegemonyPool`), `passiveModifiers: ModifierHook[]` (e.g., flat `+4` stealth bonus vs. multiple searchers; PDB `-1` shift including doubly suppressed Level 0 `down`), `activatedAbility?: EffectBlock` (including `targetConstraint: "detected_enemy_character_same_planet"`), `assetRefs: { icon }`.
6. **`units.schema.json`:** `id`, `role`, `unitClass` (`space` | `ground` | `garrison` | `detachment` | `elite` | `specialist_ambush`), `recruitmentCategory` (`urban` | `wild` | `space` | `any` — governs Galactic insurgent `urban`/`wild` purchase-type restriction), `terrainSpecialization?` (optional enum matching `galaxy.schema.json`'s 6 specialized terrains for ground combat bonuses), `mobile`, `spaceStrength`, `groundStrength`, `endurance`, `navigationRating?` (required for space-capable units + `exceptionalNavigationModifier?`), `searchRating`, `evasionRating`, `detectionRating`, `forcePointCost`, `resourceCost`, `upkeepCost`, `unpaidUpkeepBehavior` (`replace_or_remove` | `remove`, `replacementUnitId?`), `transportCapacity`, `canInterceptInOrbit`, `canRakeFire`, `canOrbitalAssault`, `ambushOnCharacterSearch`, `atrocityCapabilities: ("devastate_environ" | "destroy_planet")[]`, `hiddenStrength`, `recruitmentSources` (`hq_only` | `resource_track` | `force_points` | `uprising` | `off_map_reinforcement`), `assetRefs: { counterIcon }`.
7. **`missions.schema.json`:** `id`, `code`, `role`, `name`, `allowedForCamp`, `minLetters`, `maxLetters`, `multiLetterBehavior`, `assignPrerequisites`, `completionPrerequisites?`, `bonusDrawFormula`, `outcomesByLetterCount`, `onFailureEffects?`, `onAbortEffects?`, `availableTiers`, `actionDrawMode?` (`environ_size` | `bonus_only` | `alternate_draw` | `direct_check`), `checkAttribute?`, `triggersRebellionOnAbort?`, `triggersRebellionOnAttempt?`, `disturbsPrisoner?`, `repeatableOnPlanet?`, `assetRefs: { icon? }`.
8. **`events.schema.json`:**
   - **Action Deck:** Single shared deck (`copies` per card) where each card defines explicit per-environ outcome branches (`urban` | `wild` | `special`) containing declarative `eventEffect`, `missionSymbols`, `suppressDuplicateKey`, `allowRepeatedSearch`, and `bonusDrawEligible`.
   - **Galactic Events Deck (Tier 3):** Non-recycling deck cards with `targetPhase`, `visibility: "public"`, `duration` (`immediate` | `until_game_turn_end` | `permanent`), and `effects: EffectBlock`.
   - **Planetary Secrets Pool (Tier 3):** `id`, `secretType` (`trap` | `cache` | `native_ally` | `archive_intel` | `hazard` | `special_site`), `revealTiming` (`insurgent_opposing_search_start` | `deliberate` | `intel_reveal` | `global`), `privateToDiscoverer`, `removableByArchive`, `oneShot`, `rebellionResourceExempt: boolean`, `effects: EffectBlock`.
   - **Encounters & Creatures Catalog:** *(Shipped inside `data/galaxy/`)* Typed `speciesProfiles` (terrain, combat, endurance, political modifiers) and `creatures` (combat, endurance, environ affinity, `oncePerGame: true`, encounter effects; includes original campaign wild-environ encounter profile with `combat: 6, endurance: 4`).
9. **`scenarios.schema.json`:** `id`, `name`, `ruleset` (`#/$defs/RulesetConfig`, governing `tier`, `variantProfile`, `hqMode`, `hqRelocationCooldownPlayerTurns`, `hqRelocationInterruptionCooldownPlayerTurns`, baseline ambiguity switches §3.4, and typed variant flags §3.5), `activeSystemIds`, `planetOverrides?`, `reserveOperativeIds?`, `turnLimit`, `startingForces` (initial unit/character/possession/transport placements), `reinforcements`, `victorySchedule`, `assetRefs: { scenarioMap, briefingArt }`, and **`instantVictory`** (required in every scenario; Tier 3 historical draft AST sketch below):
   - Historical draft `instantPredicates: [{ id, winner: Role, evaluationWindow: "immediate" | "end_of_hegemony_player_turn" | "end_of_game_turn", condition: ConditionExpr }]`
   - `runningTerritorialSchedule?: { id, role: Role, evaluationWindow: "end_of_hegemony_player_turn" | "end_of_game_turn", threshold: number, weights: { centralSeat, firstProvinceCapital, otherCapital, starFaringHomeworld, standardPlanet } }`
   - `endOfGameScoring?: { id, turnDeadline: number, evaluationWindow: "end_of_game_turn", deadlineScoreThreshold?: { role: Role, minScore: number }, tieBreaker: Role, schedules: [{ scoringRole: Role, metric: ScoringMetric, subject: SubjectSelector, weight: number, planetClassWeights?: { centralSeat, firstProvinceCapital, otherCapital, starFaringHomeworld, standardPlanet }, cap?: number }] }` where `scoringRole` declares which role receives points for that schedule entry, `planetClassWeights` supplies class weights for `controlled_planets_weighted` even when `runningTerritorialSchedule` is absent (using **highest single matching planet class only — non-stacking**, ordered `centralSeat > firstProvinceCapital > otherCapital > starFaringHomeworld > standardPlanet`, identically in both `runningTerritorialSchedule` and `endOfGameScoring`), closed `ScoringMetric` is `"controlled_planets_weighted" | "political_loyalty_delta" | "operatives_eliminated" | "operatives_captured" | "intel_mission_vp_capped" | "named_planet_subset_controlled" | "hq_revealed_status" | "rebellions_active"`, and **`SubjectSelector` is a strict discriminated union**: `{ kind: "all_planets" } | { kind: "named_planet_ids", planetIds: string[] } | { kind: "all_role_operatives", role: Role } | { kind: "role", role: Role }`. Enforced metric-to-selector compatibility: `controlled_planets_weighted` / `political_loyalty_delta` / `rebellions_active` → `all_planets` (evaluating `scoringRole`'s controlled planets / loyalty delta / active rebellions); `named_planet_subset_controlled` → `named_planet_ids` (evaluating `scoringRole`'s control of those planets); `operatives_eliminated` / `operatives_captured` → `all_role_operatives`; `intel_mission_vp_capped` / `hq_revealed_status` → `role`. Deadline precedence: when `deadlineScoreThreshold` is present, it resolves first (`score >= minScore` wins for `deadlineScoreThreshold.role`; `< minScore` wins for opponent); `tieBreaker` applies strictly on exact symmetric side-score ties when `deadlineScoreThreshold` is omitted.
   - `terminalPrecedence: string[]` (total deterministic ordering across **all** instant predicate IDs, running territorial schedule IDs, and end-of-game scoring IDs).
10. **`effects.schema.json` (Complete Closed Declarative Grammar — Zero Scripting):**
    - **`ConditionExpr`:** `allOf` | `anyOf` | `not` over pure predicates (`planet_political_state_is`, `planet_control_is`, `loyalty_compare`, `pdb_level_compare`, `pdb_posture_is`, `sovereign_status_is`, `has_unrevealed_secret`, `resource_compare`, `has_persistent_camp`, `has_trait`, `has_possession`, `is_home_planet`, `is_royal_affiliated`, `unit_present`, `character_detected`, `character_is_prisoner`, `character_undisturbed_this_turn`, `sole_combatant`, `province_capital_controlled`, `tier_at_least`, `ruleset_flag`, `flag_set`, `creature_alive`, `hq_revealed`, `all_role_characters_neutralized`, `role_controlled_planet_count_compare`, `game_turn_compare`, `checkpoint_is`, `named_planets_controlled_by`).
    - **`TargetSelector`:** `mission_team`, `mission_leader`, `random_mission_operative`, `chosen_operative`, `target_character`, `detected_enemy_character_same_planet`, `current_environ`, `current_planet`, `all_planets_in_system`, `all_planets_in_province`, `linked_starfaring_planets`, `all_units_in_environ`, `chosen_unit_by_filter`, `hidden_hq_site`, `acting_role`, `opposing_role`.
    - **Control Flow & Checks:** `if_then_else`, `prompt_choice` / `select_target` (suspending into `pendingDecisions` per R6), `attribute_check`, `roll_table`, `apply_modifier` (with `duration`: `this_mission` | `this_combat` | `this_phase` | `this_player_turn` | `this_game_turn` | `until_cleared` | `permanent`).
    - **Closed Domain Operations:**
      - *Politics & Control:* `shift_loyalty`, `set_political_state`, `trigger_rebellion`, `stop_rebellion`, `evaluate_planet_control`, `trigger_domino_check`, `declare_atrocity`, `destroy_planet`, `adjust_track`.
      - *Units & Combat:* `spawn_unit`, `remove_unit`, `damage_unit`, `convert_unit`, `move_unit`, `adjust_defense_base`, `suppress_defense_base`, `trigger_combat` (`operative` | `environ_military` | `orbital_space` | `raking` | `orbital_assault` | `pdb_attack`), `trigger_encounter` (`local_populace` | `creature` | `squad_attack`), `trigger_search`.
      - *Characters, Prisoners, Camps & Sovereigns:* `move_character`, `wound_character`, `heal_character`, `capture_character`, `release_character`, `escape_character`, `kill_character`, `disable_character`, `mark_character_disturbed`, `set_detected_status`, `recruit_character`, `summon_sovereign`, `abort_mission` (`suppressRebellionTrigger: boolean`), `set_persistent_camp`, `remove_persistent_camp`.
      - *Possessions:* `grant_possession`, `transfer_possession`, `set_possession_custody`, `consume_possession` (`returnToPool: boolean`), `damage_possession`, `repair_possession`, `destroy_possession`.
      - *Secrets, Decks, Intel, HQ & Scoring:* `inspect_secret` (role-private), `reveal_secret` (public), `place_secret`, `remove_secret`, `mark_creature_eliminated`, `draw_bonus_action`, `cancel_or_redraw_action`, `reshuffle_deck`, `grant_intel` (`eliminate_hq_candidates` | `reveal_hidden_stack` | `reveal_secret` | `reveal_strategic_assignment`), `reveal_hq`, `relocate_hq`, `adjust_resource` (`force_points` | `hegemony_tax` | `insurgent_resources` | `strategic_assignments`), `set_assignment_restriction`, `set_flag`, `advance_quest`, `add_victory_points`.
11. **`theme-tokens.schema.json`:** Allowlisted `--sc-*` hex theme tokens validated for `assets/ui/theme-tokens.json`.
- **Asset Reference Conventions:** Every `assetRefs` field resolves via containment-checked relative forward-slash paths inside `assets/`; SVGs enforce static viewBox/sanitization rules; all referenced media must appear in `assets/SOURCES.md`.

---

## 3. Clean-Room Core Host & Complete 3-Tier Rules Specification (`starcell-engine`)

### 3.1 Milestone 1A — Foundational Host, Information Barrier & Forward-Model Core

**Mandatory Prerequisite:** Milestone 1A lands **before any rules module** so every rules transition, UI client, and AI planner builds atop leak-free, deterministic primitives from day one.

1. **Seat-Bound `PlayerSession`, Role-Filtered `ObservationEvent` Stream & Wire-Safe `DecisionRequest`:**
   - Replace caller-chosen `role` arguments on `GameHost` with host-issued `PlayerSession` tokens bound to a single role.
   - Every transition emits authoritative domain events projected per role into a gap-free, strictly monotonic `ObservationEvent` stream:
     ```ts
     export interface ObservationEvent {
       readonly seq: number;             // role-local, gap-free (0, 1, 2...)
       readonly turn: number;
       readonly phase: PhaseId;
       readonly causeSeq?: number;       // present ONLY if cause was visible to viewer
       readonly body: ObservationBody;   // closed union: own actions, searches (incl. negative + public strength),
                                         // detections/lost-contact, sightings, combats/rolls/modifiers,
                                         // visible card draws/discards/reshuffles, political/control updates,
                                         // reveals, private intel, phase/checkpoint boundaries
     }
     export interface ObservationBatch {
       readonly fromSeq: number;
       readonly toSeq: number;
       readonly events: readonly ObservationEvent[];
       readonly snapshot: ObservedState;
     }
     export interface WireDecisionRequest { // pure JSON across Web Worker postMessage / WebSocket
       readonly promptOrdinal: number;      // deterministic role-local counter derived from observation stream
       readonly decisionToken: string;      // opaque capability token (NEVER fed to AgentRng or AI logic)
       readonly kind: DecisionKind;
       readonly deadlinePhase: PhaseId;
     }
     export interface DecisionRequest extends WireDecisionRequest {
       readonly legalActions: LegalActionSpace; // reconstructed locally by worker/client from (ObservedState, PublicRules)
     }
     ```
   - **Fold Invariant:** `foldObservations(events[0..n])` equals `snapshot`'s observable fields.
2. **Closing All 11 Hidden-Information Side Channels & Non-Circular Noninterference Theorem:**
   - Publish `starcell-engine/docs/OBSERVABILITY_MATRIX.md` mapping `(entityField × viewerRole × {existence, location, identity, strength, status} × revealTrigger × expiryTrigger)`.
   - **Opponent Prompts:** Opponent `pendingDecisions` project strictly as `{ role, waiting: true }`.
   - **Host-Internal Revisions & `decisionToken`:** Host preserves internal monotonic command revisions for audit/replay while **explicitly removing both global `revision` and global `actionCount` from `ObservedState`**, exposing only role-local `obsSeq` and opaque `decisionToken`s (plus simultaneous commitment barrier slots that never fail with probing `STALE_REVISION` leaks).
   - **Public-Only Legality & Reaction Windows:** `enumerateLegal(observed, publicRules)` reads **only** `ObservedState` + `PublicRules`. Hidden-fact outcomes resolve via role-filtered outcome events (never an `INVALID_ACTION` oracle). Reaction windows open strictly on public triggers and always offer `pass`.
   - **Ephemeral Viewer Handles & Canonical Ordering:** Unrevealed/re-hidden entities use viewer-local handles rotated upon losing contact. Collections sort deterministically by **manifest declaration index** (public entities) and **first-observed `obsSeq`** (viewer-local handles)—never entity ID strings.
   - **Split Loader Views & Host-Private Saves:** `engine/loader` emits `PublicSetup`, `RoleSetup[role]`, and `HostSetup`. Save archives segregate host-private state/agent snapshots/decision records from viewer streams; replay headers record `{ engineVersion, schemaVersion, rulesHash, campaignId, campaignVersion, scenarioId, rulesetConfig }`; replay scrubbers read role streams until game completion.
   - **Normative Noninterference Theorem (R5 Test Criterion):** *"For any two host trajectories whose role-`r` **permitted views** are identical—where the permitted view is computed by an independent reference projector derived directly from `OBSERVABILITY_MATRIX.md` (never reusing the production projector)—with equal `RoleSetup[r]`, role-`r` submitted actions, `agentSeed`, and `WorkBudget`, and with the wall-clock watchdog disabled, the production projected snapshots, `ObservationEvent` batches, `LegalActionSpace` enumerations and ordering, prompt metadata (`kind`, `promptOrdinal`), validation error codes, agent beliefs, and selected actions for role `r` are bit-identical."* Validated with **11 dedicated leak-mutation tests** (injecting one deliberate leak per vector—opponent prompt kind, global revision, event-body/`causeSeq` leak, legal-action leak, reaction trigger leak, error oracle, handle persistence, raw scenario leak, host-seed leak, deck-order leak, unrevealed-HQ leak—and requiring CI to catch 100%).
3. **Domain-Split 256-Bit Host PRNG & Isolated Opaque `AgentRng`:**
   - Host PRNG uses 256-bit state (Xoshiro256** seeded via SplitMix64 locally/in Arena; keyed ChaCha20/HMAC-DRBG in `RemoteGameHost` PvP) split across independent domains (`setup`, `action_deck`, `galactic_deck`, `secrets`, `combat`, `detection`, `search`, `movement`).
   - Host generates an independent `agentSeed` per AI seat at match start (stored host-side; never derived from `matchSeed`). Agents receive opaque `AgentRng { nextU32(): number; nextFloat(): number; fork(label: string): AgentRng }` with no readable seed/state fields, formally separated into two keyed domains:
     - **Observation/Belief Domain:** `H(agentSeed, "belief", eventSeq, sampleIndex)` — forked per individual event `seq` (guarantees batch-partition invariance regardless of transport grouping).
     - **Decision Domain:** `H(agentSeed, "decide", roleObsSeq, promptOrdinal, sampleIndex)` — never fed `decisionToken` or global revision.
4. **Decoupled Generic Forward Model (`RulesState`, `SimState`, `ChanceSource`) & `LegalActionSpace`:**
   ```ts
   export type SimState = Brand<RulesState, "determinized">; // structurally unassignable from GameState
   export interface ChanceSource { resolve<T>(node: ChanceNode<T>): T; }
   export function step<S extends RulesState>(
     state: S, action: ActionPayload, chance: ChanceSource
   ): StepResult<S>;
   export function determinize(
     obs: ObservedState, rules: PublicRules, particle: BeliefParticle, rng: AgentRng
   ): SimState;
   export interface LegalActionSpace {
     enumerate(limit?: number): readonly ActionPayload[];
     contains(action: ActionPayload): boolean;
     sample(rng: AgentRng): ActionPayload;
     categories(): readonly ActionCategorySummary[];
   }
   ```
   - Generic `step<S extends RulesState>` preserves `SimState` branding across arbitrary multi-step rollouts; `RulesState` excludes host RNG and `actionLog` and uses copy-on-write structural sharing.
   - **Projection Consistency Property Test:** `projectStateForSide(determinize(obs, rules, particle, rng), role)` deep-equals `obs` on all observable fields for every sampled particle.
   - Combinatorial phases decompose into bounded atomic micro-actions (one stack move, one interception commitment, one environ search, one operative-mission assignment, one atomic final-assignment possession transfer per transfer window guaranteeing phase termination without `A→B→A` cycles), with zero sub-step information leakage before final commit.
   - **Simulation-Mode Throughput Gate:** `step()` executes in `<= 30 µs` median (Tiers 1–2) and `<= 75 µs` median (Tier 3 stress sandbox), keeping `Expert`'s `maxSimSteps: 2,000` budget comfortably inside `<= 200 ms` median / `P95 <= 350 ms` / `P99 <= 500 ms`.

### 3.2 Exact Hierarchical Turn, Setup, Interrupt & Phase State Machine (All 3 Tiers)

The phase state machine tracks `(gameTurn, strategicStage, playerTurnOrdinal, turnSlot, activeRole, phase, segment, interruptStack)` where `playerTurnOrdinal` is a **match-wide monotonic counter** (`1, 2, 3, ...`, never resetting across Game Turns) and `turnSlot` tracks the intra-turn player slot (`1..2` in Tiers 1–2; `1..4` in Tier 3). Each **`InterruptFrame`** explicitly stores `{ suspendedPhase, suspendedSegment, affectedEntityIds, remainingDecisions, returnPoint, cancellationPredicates }`, verified by a nested-interrupt golden trace test per tier.

| Tier | Complete Authoritative Sequence |
|---|---|
| **Tier 1 — Star System** | **Setup** (initial PDBs, validated political/control states, unit/character/possession placements) → **Per Game Turn:** *(1) Insurgent Player Turn:* `[Movement (incl. Insurgent PDB restoration window) → Enemy Reaction → Environ Military Combat → Opposing Search (Hegemony searches detected unaccompanied Insurgents) → Active Missions (one environ at a time: start-of-phase atomic possession transfer → assign → ordinary draws → bonus draws → environ reshuffle; plus Insurgent Activity-Based Healing for inactive wounded characters)]` → *(2) Hegemony Player Turn:* `[Movement (incl. Hegemony PDB restoration window) → Enemy Reaction → Environ Military Combat → Opposing Search (Insurgent searches detected unaccompanied Hegemony characters) → Active Missions (one environ at a time; plus Hegemony Activity-Based Healing)]` → *(3) Control Checkpoint, Cleanup & Victory Evaluation*. |
| **Tier 2 — Province** | **Setup** (starting Force Point unit purchases & deployment, PDBs, characters/possessions) → **Per Game Turn:** *(1) Reinforcements, Force Points & Deployment* → *(2) Insurgent Player Turn:* `[Interplanetary Military Movement (with immediate orbital entry/exit interception AND stationary orbital interception window before space combat) → Military Space Combat → Character Movement (incl. optional relocatable_extension HQ initiation window; ship-by-ship detection) → Surface Military Movement → Enemy Reaction → Environ Military Combat → Orbit Reorganization → Opposing Search (Hegemony) → Active Missions (one environ at a time; start-of-phase atomic possession transfer & repair; Insurgent Activity-Based Healing)]` → *(3) Hegemony Player Turn:* `[Mirror Province Sequence; Opposing Search (Insurgent); Hegemony Activity-Based Healing]` → *(4) Control Checkpoint (relocatable_extension transit completion resolves strictly BEFORE victory evaluation), Unspent-FP Expiry, Cleanup & Victory Evaluation*. |
| **Tier 3 — Galactic (4 Player Turns / Game Turn)** | **Setup Sequence:** *(1) Planetary-secret placement → (2) Hegemony private strategic-assignment 14-card queue prearrangement → (3) Insurgent secret HQ selection (strictly before opposing deployment) → (4) Hegemony military & character deployment → (5) Insurgent character/transport/initial deployment*. **Per Game Turn:** *(1) Galactic Event Stage* → *(2) Resource Administration Stage* (scheduled single-province taxation [excluded Turn 1], compulsory maintenance before purchases, purchases & deployment, PDB posture) → *(3) Strategic Assignment Stage* (reveal active card; lift restrictions if HQ was disclosed in a prior game turn; reconstruct exhausted deck) → *(4) Player Turn 1: Insurgent* (full Province sequence incl. optional `relocatable_extension` initiation in Character Movement, Insurgent Healing, & secret reveal at opposing-search start) → *(5) Player Turn 2: Hegemony* (full Province sequence incl. Hegemony Healing) → *(6) Mid-Turn Control & Galactic Victory Checkpoint (`relocatable_extension` transit completion resolves strictly BEFORE victory evaluation)* → *(7) Player Turn 3: Insurgent* (full Province sequence incl. optional `relocatable_extension` initiation in Character Movement, Insurgent Healing, & secret reveal at opposing-search start) → *(8) Player Turn 4: Hegemony* (full Province sequence incl. Hegemony Healing) → *(9) End-of-Turn Control, Galactic Event Expiry, Cleanup & Galactic Victory Checkpoint (`relocatable_extension` transit completion resolves strictly BEFORE victory evaluation) → Advance Game Turn*. |

### 3.3 Mandatory Mechanical Subsystems & Normative Rules Compliance Matrix

1. **Orthogonal Visibility & Complete Search Subsystem (`engine/rules/search`):**
   - Visibility is modeled as **independent orthogonal state dimensions**: `detectionState` (`undetected` | `detected`), `encounterFound` (`boolean`), `militaryAccompanied` (`boolean`), `unitStrengthRevealed` (`boolean`), `possessionConcealed` (`boolean`), and `secretKnowledgeByRole`.
   - **Target & Searcher Eligibility:**
     1. Ordinary operative search targets **only detected** opposing characters who are **not** stacked with military units. Undetected operatives and military-accompanied characters are ineligible, and ordinary operative searches never reveal a hidden HQ. *(In `hqMode === "relocatable_extension"`, Hegemony may instead declare an explicit **HQ Sweep** during Hegemony's Opposing Search phase in any publicly HQ-eligible environ where Hegemony has eligible searchers—regardless of whether detected characters or the HQ are present—so search legality never leaks HQ location; executing an HQ Sweep as a character or all-in military search consumes that search group's search for that environ in that phase and applies standard searcher detection/reveal rules and `environ.searchModifier`.)*
     2. A character accompanying military units cannot independently conduct a character search, **but may detach from military accompaniment immediately before conducting a character search** (and a military-search leader cannot also participate as an independent character searcher in the same search phase).
     3. Both search types require eligible friendly searchers in the **same environ**; ordinary search occurs **only during the opposing player's turn** (golden test: zero `ordinary_search` actions legal for the active role).
     4. Separate character and military searches may execute in either permitted order; **character searchers automatically become detected even on failure**; **all-in military search** reveals and commits every friendly military unit in the environ (specialist ambush detachments may still trigger on a successful *character* search).
     5. **Each successful search group independently earns its corresponding combat opportunity**; **declining combat clears `encounterFound` status while preserving `detectionState === "detected"`**; `encounterFound` also expires post-combat (with tests for withdrawal & subsequent re-search eligibility).
     6. **Mission-event searches** select an eligible mission group, exclude previously searched groups during that phase, and respect subsequent search prohibitions.

2. **Decoupled 5-Dimension Politics & Exhaustive Planet Control Truth Table (`engine/rules/politics`):**
   Independently tracks: (1) numeric loyalty, (2) political state (`hegemony_state` | `in_rebellion` | `insurgent_state` | `rebellion_stopped` | `destroyed`), (3) actual controlling role (`hegemony` | `insurgent` | `uncontrolled`), (4) military occupation (`none` | `hegemony_only` | `insurgent_only` | `both`), and (5) PDB level (`0..2`) & posture (`up` | `down`).
   - **Loyalty & Defense-Base Rules:** Loyalty track is **inactive** during both `in_rebellion` AND `insurgent_state`; successful Pacify Uprising (`rebellion_stopped`) **restores active loyalty at the unrest threshold** and **`rebellion_stopped` permits loyalty changes**. Defense-base use requires **actual control** (subject to the explicit rebellion-restoration exception); Tier 1 PDB restoration follows alternating role-specific movement windows; control changes preserve PDB level; characters alone never confer control; Pacify Uprising is legal on both `in_rebellion` and `insurgent_state` planets; renewed rebellion after `rebellion_stopped` spawns no new militia save explicit event exception.
   - **Validation Gate:** Loader & runtime reject any contradictory initial political-state / controlling-role / occupation / PDB combination (backed by exhaustive reachable-state and invalid-state tests).

   | Political State | Military Presence | PDB Posture | Actual Controller | Transition, Loyalty & Timing |
   |---|---|---|---|---|
   | `hegemony_state` | `hegemony_only` \| `both` \| `none` | `up` \| `down` | `hegemony` | Loyalty active; Hegemony may use PDB; Ignite Uprising → `in_rebellion` |
   | `hegemony_state` | `insurgent_only` | `up` | `hegemony` | Loyalty active; Hegemony may use PDB |
   | `hegemony_state` | `insurgent_only` | `down` | `uncontrolled` | Loyalty active; neither uses PDB; returns immediately if presence/PDB restores |
   | `in_rebellion` | `hegemony_only` \| `both` | `up` \| `down` | `uncontrolled` | Loyalty inactive; neither uses PDB; Pacify Uprising → `rebellion_stopped` |
   | `in_rebellion` | `insurgent_only` \| `none` | `down` | `uncontrolled` | Loyalty inactive; Insurgent may raise PDB `up` per explicit rebellion-restoration exception |
   | `in_rebellion` | `insurgent_only` \| `none` | `up` | `uncontrolled` *(during turn)* → **`insurgent`** | **3rd Conversion Condition:** Loyalty inactive; if this holds at **end of a Hegemony Player Turn**, converts to **`insurgent_state`** with controller **`insurgent`** (triggers Insurgent-control domino check) |
   | `insurgent_state` | `insurgent_only` \| `both` \| `none` | `up` \| `down` | `insurgent` | Loyalty inactive; Insurgent may use PDB; Pacify Uprising → `rebellion_stopped` |
   | `insurgent_state` | `hegemony_only` | `up` | `insurgent` | Loyalty inactive; Insurgent may use PDB |
   | `insurgent_state` | `hegemony_only` | `down` | `uncontrolled` | Loyalty inactive; neither uses PDB (reversible) |
   | `rebellion_stopped` | `insurgent_only` \| `both` \| `none` | `up` \| `down` | `uncontrolled` | Loyalty active (restored at unrest threshold; shifts permitted); neither uses PDB until sole Hegemony occupation |
   | `rebellion_stopped` | `hegemony_only` | `up` \| `down` | **`hegemony`** | **Immediate Conversion:** Immediately transitions political state back to **`hegemony_state`** (loyalty active; Hegemony uses PDB) |
   | `destroyed` | `none` (irreversible) | `n/a` | `uncontrolled` | Permanent (atrocity destruction); loyalty inactive; removes any territorial VP |

3. **Movement, Defense Bases & Exact Orbital/Planetary Detection (`engine/rules/movement`, `engine/rules/detection`):**
   - Once-per-segment movement; ship-by-ship resolution; surface vs. atmospheric flight; mobile vs. non-mobile restrictions; independent departure & arrival detection checks; military escorts bypassing ordinary ship detection; already-detected transport modifiers; detection propagation to accompanying characters (with military-stack exception); detection clearance via surface movement, inter-system jump, or departing a planet where opponent is ineligible to run detection.
   - Pilot navigation and ship maneuver mutually cap evasion; only owner may pilot (`navigation >= 1`, respecting generic hegemony vs. individual ship rules); repeated damage destroys an already-damaged ship; per-role environ stacking caps with immediate excess-unit resolution; reaction eligibility per destination, origin restrictions, and passenger exceptions.
   - **Exact Defense-Base & Orbital Detection Rules:**
     - Voluntary PDB level reduction by owner; Tier 1 PDB restoration timing & no level upgrades; separate resolution for starter-tier PDB attack (reciprocal losses) vs. higher-tier raking attack (one-sided per crossing, survivors continue); Galactic capital-loss lockout prohibiting PDB posture changes in that province.
     - **Operational Level 1–2 PDBs (`up`)** retain their normal exceptional damage and destruction outcomes on the Detection Table.
     - **Operational Level 0 PDBs (`up`)** downgrade those exceptional damage/destruction outcomes to ordinary detection (`D`).
     - **`down` or absent PDBs** require **5 eligible orbital strength points** to establish equivalent Level 0 detection (with exceptional outcomes downgraded to ordinary detection).
     - Each **additional complete group of 3 eligible orbital strength points** grants **1 leftward column shift** on the Detection Table.
     - **Intercepting orbital forces are excluded** from the orbital detection strength contribution.
     - Scanner-class `-1` PDB shift turns Level 0 `up` into effectively `down` (5 orbital strength needed) and Level 0 `down` into doubly suppressed (**10** eligible orbital strength points needed for Level 0 detection).
     - Boundary tests required for every posture, strength threshold (`0, 2, 3, 4, 5, 7, 8, 10, 11, 12, 13` — explicitly covering `2/3` first shift for an `up` base and `12/13` first shift for a doubly suppressed base), intercept exclusion, and exceptional outcome.

4. **Military Combat & Casualty Fulfillment (`engine/rules/military-combat`):**
   - Active-side declaration priority; mandatory participation of eligible units; defender-favorable odds rounding and column clamping before modifiers; separate attacker and defender rolls on the same adjusted column; one leader per side (differential leadership + terrain exceptions); terrain specialization bonuses; elite squad modifiers & terrain exceptions; specialist ambush detachment restrictions when alone vs. accompanying ordinary forces.
   - **Whole-Unit Casualty Fulfillment:** Remove whole units maximizing fulfilled strength **without exceeding** the loss result (regression test: two strength-3 units suffering 2 loss points remain intact).
   - Immediate squad attack on characters whose accompanying ground forces are destroyed (distinct from destroyed space escorts); immediate uprising combat & its special leadership treatment.

5. **Operative Combat, Wounds, Activity-Based Healing & Prisoners (`engine/rules/character-combat`):**
   - Attacking force category & permitted combat modes; fixed capture-vs-elimination intent declared at encounter start; active vs. inactive defenders chosen each round; defender-only withdrawal (partial escapes, failed-withdrawal penalties); mode damage multipliers; wound allocation reducing combat rating (floored at `0` before possession bonuses), endurance exhaustion & elimination; capture results from either side's roll; random selection among eligible active defenders after wounds; capture cancellation if capturing force is eliminated; guard assignment, transfers, rescue, unguarded release & mission restrictions.
   - **Sole Disabled Combatant:** Disabling item (`detected_enemy_character_same_planet`) disabling sole opponent triggers automatic capture or elimination (victor's choice).
   - **Activity-Based Healing (Scheduled in Owning Player's Mission Phase — All 3 Tiers):** Wounded operatives recover **all** damage automatically when they take no active role throughout their owning Player Turn (skipping missions, combat leadership, ship piloting, and solo foot moves; riding passively aboard transports or escorting military stacks stays permitted, while medical traits/items trigger in their declared windows). Captives recover only if left completely untouched for the turn (no questioning or any mission activity, including opponent missions); when questioning is paused, the captive's side receives the healing choice.
   - Complete local populace & unique creature encounters (eliminated unique creatures never recur; missing-creature encounter cleanly falls back to no-encounter/redraw per declarative event spec).

6. **Tier-by-Tier Mission Catalog & Action Deck (`engine/rules/missions`):**
   - **Resolution Rules:** Max 1 mission per operative; max 1 instance per mission category per environ; one environ resolved completely before next; shared ordinary draw allowance by environ size; event resolution before mission symbols; optional early termination forfeiting remaining bonus draws; duplicate/contradictory event suppression (with repeated-search exception); random selection of eligible mission groups; immediate removal of completed/aborted groups from subsequent draws; partial-success continuation decisions; separate bonus draws per surviving mission (ignoring ordinary events); **return & reshuffle Action Deck after each environ completes**. Prerequisites checked at assignment and completion; aborted Diplomacy/Coup and Charter Petition / Mandate never trigger rebellion. Normative tier specifications (`plans/phase-1-star-system-plan.md`, `RULES_SPEC_T2.md`, `RULES_SPEC_T3.md`) each include a complete **mission-by-mission acceptance matrix**.
   - **Tier-by-Tier Operational Mission Catalog:**

   | Tier | Core Missions | Key Eligibility, Resolution, Thresholds & Special Rules |
   |---|---|---|
   | **Tier 1 (`star_system`)** | Diplomacy, Ignite Uprising, Pacify Uprising, Sabotage, Turn Garrison, Coup, Targeted Elimination/Sanction Target, Recruitment, Acquire Contraband, Extract Detainees, Establish Safehouse, Field Reconnaissance | **Diplomacy** (`diplomacy`, no rebellion on abort); **Ignite Uprising** (assignable prior to unrest *only* when an Insurgent Diplomacy or Coup mission is also assigned in the same environ during the same Mission Phase; `unrest` required at *completion*; **1 matching symbol** completes Ignite Uprising); **Pacify Uprising** (legal on `in_rebellion` & `insurgent_state`; **2 matching symbols** required for completion); **Coup** (operative-led Coups require `intelligence >= 2`, except camp exceptions; `checkAttribute: leadership` with highest `leadership` + Coup Rating for bonus draws, repeated-coup prevention, no rebellion on abort); **Targeted Elimination / Sanction Target** (`bonusDrawAttribute: intelligence`, `checkAttribute: intelligence`, failed elimination d6 failure roll/exposure); **Persistent Camp** (restricted mission set); **Field Reconnaissance** (capped `±1 VP` on dual-symbol completion in Tiers 1–2) |
   | **Tier 2 (`province`)** | All Tier 1 + Charter Petition, Orbital Prisoner Extraction | **Charter Petition** (`diplomacy`, regional threshold, never triggers rebellion on attempt/failure); **Orbital Prisoner Extraction** (both roles, code `J`, `actionDrawMode: "bonus_only"`, limited to **1 extraction mission per planet/orbit per Mission Phase** with 1 owner-piloted undamaged personal transport + pilot `navigation >= 2` + passengers, 1 letter frees 1 prisoner, 0 letters triggers 6-way mishap roll: `1–3` none, `4` damaged [destroyed if already damaged], `5` destroyed+captured, `6` destroyed+killed) |
   | **Tier 3 (`galactic`)** | All Tier 1–2 + Excise Raid, Blockade Strike / Orbital Bombardment, ISD Interrogation, Galactic Intelligence, Charter Expedition | **ISD Interrogation** (`intelligence`, requires same environ/prisoner stack, excludes guards/prisoners from other missions, disturbs prisoner blocking healing, yields Hegemony HQ intel gain); **Galactic Intelligence** (role-specific: Hegemony dual-symbol yields up to 2 HQ candidate planet exclusions (forcing mandatory 9th-gain disclosure in Classic Fixed HQ); Insurgent dual-symbol grants player-selected choice of 1 reward—inspect 1 unrevealed Planetary Secret OR peek at the next unrevealed Strategic Assignment card OR reveal 1 hidden Hegemony military stack—never exclusions of its own HQ); **Excise Raid** (alternate draw); **Blockade Strike / Orbital Bombardment** (alternate resolution with distinct partial-success damage/suppression vs. zero-success counterfire/exposure outcomes) |

7. **Possession Lifecycle & Ownership (`engine/rules/possessions`):**
   - Lifecycle modes (`reusable`, `repairable`, `expended_to_pool` [returns to acquisition pool unless destroyed], `permanently_destroyed`) separated cleanly from runtime custody state (`owned`, `confiscated`, `dropped`, `in_pool`).
   - Acquisition-time assignment vs. start-of-insurgent-missions atomic redistribution (same-environ / same-stack transfer limits); max 1 companion & 1 personal ship per eligible owner; concealed until declared/used; mission bonuses declared before drawing; capture/elimination possession disposition & ship retention vs. unaccompanied ship loss; generic hegemony vs. individually restricted ships; non-repairable exceptional transport behavior; replacement ship caps; companions excluded from hiding-group size (counted only for ship passenger capacity); hushfield-class flat `+4` stealth bonus even vs. multiple searchers; orbital-intelligence item classified via `classificationByProfile` under `ruleset.corrections.possessionClassification` (`faq`: `"object"`; `as_printed`: `"companion"`).

8. **Province Space Operations, Recruitment, Domino, Sovereigns & Repair (`engine/rules/province`):**
   - **Hyperjump & Drift:** Shortest weighted route, navigation comparison using military `navigationRating` / minimum stack navigation + stack penalties + leader/exceptional-movement declarations + independent personal ships; two Drift states (`minor_drift`, `deep_drift`), permitted exceptional actions, compulsory next-turn recovery, restricted deep-drift destinations.
   - **Interception, Transport, Space Combat & Landings:** Immediate entry/exit interception **plus** stationary orbital interception window (ordered before space combat); whole-stack commitment; interceptor consumption; aggregation of separate interceptions; no voluntary reinforcement of an active interception stack (distinct from committing reserves to a later moving stack); carrier loading/capacity/unloading/combat exclusion/carrier loss; characters in space may transfer to/accompany any military unit with which they began the turn stacked; space combat ordering (mandatory intercepted battles → survivor release → optional subsequent battle, mutually exclusive with PDB attack, space leadership eligibility); landing (separate surface move, 1-for-1 orbital blocking, mover selects blocked units); fleet-detachment detection attack (shield differential, withdrawal, single-round damage); **Determined Assault (attacker-only declaration, minimum strength `>= 3` per participating ordinary unit, `-2` column shift in defender's favor, `2×` losses for both sides, excludes PDB targets)**; orbit reorganization (clear interception status, regroup, resolve temporary PDB suppression).
   - **Province Economics, Domino, Sovereigns & Repair:** Unspent force points expire (no Galactic upkeep); scenario reinforcements, capital restrictions, off-map entry routes (including eligible off-map elite reinforcements), force-pool limits, PDB expenditure restrictions; **3-family Star-Faring Domino Propagation** (1: a **single qualifying Diplomacy or Coup mission resolution** shifting loyalty `>= 2` spaces; 2: rebellion start/stop; 3: insurgent control acquisition—modeling direction, `populationHomeworlds` exceptions, capital protection, multi-population worlds, duplicate-target prevention, and delayed secondary cascades); Sovereigns (regional activation threshold, alignment, local recruitment, immediate loyalty shift without triggering rebellion, immobility/mission restrictions [except summoned sovereigns with `spaceLeadership > 0` may move between `homeEnvironId` and home-planet Orbit Box], pre-activation assassination, removal on capture); Homeworlds & Royalty (multiple homeworlds, royal affiliation bonuses, overlap, leadership); Repair (start-of-mission-phase timing, nav vs. intel checks, per-item/per-repairer caps, elite repair, damaged ship movement, non-repairable & trait exceptions).

9. **Galactic Economy, Hidden HQ Profiles, Events, Secrets, Assignments, Atrocities & Victory (`engine/rules/galactic`):**
   - **Economy:** Scheduled single-province taxation (excluded Turn 1, with Turn 1 purchasing exceptions); explicit tax rates—**`full`** (`100%` tax value, shifts planet loyalty `1` space toward unrest), **`reduced`** (`50%` of tax value **rounded up**, `0` loyalty penalty), **`waived`** (`0` tax, shifts planet loyalty `1` space toward Hegemony loyalty where below max)—with local capital loss making that province untaxable and **loss of the Central Government Seat reducing Hegemony taxation to `0` across ALL provinces until recaptured**; **explicit role-bound resource caps (`Hegemony: 99`, `Insurgent: 199`)**; compulsory maintenance before discretionary purchases; unpaid elites replaced by available veterans first and removed only when veterans unavailable; unmaintained Level 2 PDBs lose a level; capital-dependent deployment & inventory exhaustion; immediate local uprising recruitment + Galactic resource credit (respecting secret exemptions); insurgent maintenance exemption; **`urban`/`wild` restriction applies strictly to purchased unit `recruitmentCategory`** (not deployment terrain).
   - **Separated Hidden HQ Profiles (`RulesetConfig.hqMode`):**
     - **HQ Destruction Rule (Both `fixed_baseline` & `relocatable_extension`):** HQ destruction is **permanent** in both profiles: in Tier 3 Galactic it immediately wipes all stored Insurgent Resource Track points, cancels any active relocation transit, and permanently prohibits spending Insurgent Resource Track points on new units (including HQ-only elites) for the remainder of the game while preserving local uprising militia spawns; in Tier 2 Province (`relocatable_extension`), it cancels any active transit and permanently prohibits HQ-origin Force Point deployments while leaving standard scenario-declared non-HQ Force Point purchases and local uprising militia unaffected.
     - `fixed_baseline`: Secret pre-deployment selection excluding forbidden systems, homeworlds, and secret-bearing planets; **each Hegemony HQ intelligence gain eliminates up to 2 distinct remaining non-HQ eligible candidate planets, forcing mandatory HQ disclosure on the 9th gain (baseline example: 8 gains / 16 exclusions when planet eligibility is unchanged)**; purchase-triggered disclosure when placing resource-track units; **distinct disclosure rules for PDB actions** (restoring a `down` PDB does not disclose HQ; spending resource-track points to upgrade a PDB level or deploy resource-track units at HQ discloses HQ); surface & conditional orbital deployment; ordinary unsuccessful operative searches do **not** eliminate HQ candidates.
     - `relocatable_extension` (Normative Default Profile for Scenarios 2 & 3):

       | Parameter | Normative Default (`relocatable_extension`) |
       |---|---|
       | **Eligibility** | Any HQ-eligible environ **unoccupied by Hegemony military units** (not forbidden system, homeworld, or active secret planet; prior sweeps do **not** bar an environ—sweep evidence is handled purely via Bayesian likelihood) reachable by `>= 1` friendly personal transport piloted by a `navigation >= 1` owner |
       | **Cost** | `4` Insurgent Resource Points (Tier 3 Galactic) or `2` Force Points (Tier 2 Province) |
       | **Initiation Window** | Start of **Insurgent Player Turn → Character Movement** segment (exact phase ID; eligible in both PT1 and PT3 of Tier 3 Galactic, and Insurgent Turn of Tier 2 Province) |
       | **Transit & Completion Checkpoint** | HQ enters `in_transit(destinationSite)` upon initiation and completes at the **end of the immediately following Hegemony Player Turn's Control Checkpoint, strictly BEFORE victory evaluation** (interruptible if Hegemony forces engage in combat at the origin HQ environ, or on passive non-combat Hegemony entry into the origin HQ environ **strictly when `hqRevealed === true`**). **Destination eligibility is rechecked at completion:** if the destination has become occupied or otherwise ineligible, relocation fails safely—the HQ stays at its origin, the interruption cooldown applies, the cost is not refunded, and Hegemony receives no explicit notification (modeled identically inside `T_ε`) |
       | **Cooldown & Player-Turn Anchor** | Set at **initiation** to **`8` Player Turns** (Tier 3 Galactic — exact 4 Insurgent Player Turns regardless of PT1 vs. PT3 start) or **`4` Player Turns** (Tier 2 Province — exact 2 Province Game Turns), decremented by `1` at the **end of every Player Turn** (`nextEligiblePlayerTurnOrdinal = initiationPlayerTurnOrdinal + 8` [T3] / `+ 4` [T2] using match-wide `playerTurnOrdinal`). On interruption or failed destination recheck, replace remaining cooldown with **`4` Player Turns** (T3) or **`2` Player Turns** (T2). **Exact end-of-Hegemony-Player-Turn sub-step order:** (1) relocation completion / destination recheck, (2) victory evaluation, (3) end-of-Player-Turn cooldown decrement of `1` (fixing unique deterministic counter values for replay hashes and belief particles; in T2, both normal completion and Hegemony-turn failure reach `0` by `k + 4`, whereas Enemy-Reaction interruption during initiating turn `k` reaches `0` by `k + 2`). Covered by explicit tests for Galactic PT1, Galactic PT3, interrupted relocation, failed destination recheck, and Province timing |
       | **Visibility, Private Resource Balance, Refund, Transit Location & Planet Scope** | Cost debit is **private to Insurgent** and **non-refundable** on interruption or failed destination recheck: in `relocatable_extension`, the Insurgent's exact Resource Track / Tier 2 Force Point balance is **role-private** (`ObservedState` exposes to Hegemony only public resource accruals and public spending events, never the post-debit private total). During transit, HQ remains physically at its origin environ and **remains searchable/attackable at origin** until completion. Undetected initiation, completion, failed destination recheck, and clearing of `hqRevealed` emit **no explicit notification** to Hegemony (interruption via Hegemony entry/combat is observed through standard combat/search events). Every planetary intel exclusion covers **all environs on that planet**. HQ destruction follows the permanent rule above (Tier 3: wipes stored resources, cancels transit, permanently locks out Resource Track unit purchases; Tier 2: cancels transit and permanently bars HQ-origin Force Point deployments while preserving non-HQ Force Point purchases; both preserve local uprising militia) |
       | **Detection Timing, HQ Sweep & Discovery** | **Departure detection rolls at initiation** (Start of Insurgent Character Movement); **arrival detection rolls at the completion checkpoint** (immediately after destination eligibility recheck passes). All transport departure and arrival sightings use uniform **planet-level** event shapes—`detected_transport_departure(originPlanetId)` and `detected_transport_arrival(destinationPlanetId)`—and standard transport/pilot detection propagation across ordinary transports and unrevealed/revealed HQ relocations (so neither event shape nor pilot-detection status leaks HQ identity). If an **unrevealed** HQ has a detected departure or arrival, it emits only that generic planet-level sighting plus standard pilot/transport detection **without** setting `hqRevealed = true` (leaving `hqRevealed === false` for victory/combat rules until an HQ Sweep or combat confirms the exact environ). For **HQ discovery in `relocatable_extension`** (including Tier 2 Scenario 2), Hegemony may declare a public-legality **HQ Sweep** during **Hegemony's Opposing Search phase** in any HQ-eligible environ where Hegemony has eligible searchers (no detected characters required), executed as either a character search (auto-detecting searchers) or all-in military search (revealing all friendly military units in the environ), consuming that search group's search for that environ in that phase, and resolved on the standard Search Table applying `environ.searchModifier` against `environ.hidingCapacity + hqConcealmentModifier` (default `+2`); success reveals the HQ if present (`hqRevealed = true`), while failure yields `negative_hq_search(environ, publicSearchStrength)`. Ordinary operative searches do not reveal the HQ. In Tier 3, Galactic intel gains still yield up to 2 remaining distinct non-HQ eligible candidate planets per gain (assuming unchanged planet eligibility: the 7-secret fixed-baseline Classic preset yields 8×2 exclusions across 16 candidates before mandatory gain-9 disclosure, whereas the 10-secret relocatable preset starts with 13 non-HQ candidates and excludes 2/2/2/2/2/2/1/0 if un-relocated) |
       | **No Explicit Relocation Notification & Permitted Inferences** | All Hegemony candidate exclusions are stored as **immutable timestamped facts** `("not at planet P as of turn t")` and are **NEVER** visibly cleared on undetected relocation. Internally, upon completed relocation, the 9th-gain counter resets and subsequent intel gains sample **up to 2 remaining distinct non-HQ candidate planets not excluded since `lastRelocationCompletion`** (baseline examples assuming unchanged planet eligibility: exhausting 2/2/2/2/2/2/1/0 in the 10-secret relocatable preset if un-relocated, vs. 8×2 across 16 candidates in the 7-secret fixed-baseline Classic preset). `OBSERVABILITY_MATRIX.md` explicitly classifies as **permitted public inferences** (not leaks): (a) a non-disclosing 9th intel gain or repeat planet exclusion, (b) exposed-HQ instant victory failing to trigger when Hegemony previously knew `hqRevealed === true` and Insurgent controls zero planets, and (c) a Control-Checkpoint-timed `detected_transport_arrival(destinationPlanetId)` identifying the relocated HQ's planet while keeping the exact environ unconfirmed (`hqRevealed === false` for a previously unrevealed HQ) |
       | **Post-Disclosure Relocation** | Permitted once cooldown reaches `0`. If **both** departure and arrival pass undetected, `hqRevealed` clears silently to `false` at completion (before victory evaluation). If **departure** is detected on an already-revealed HQ, Hegemony observes the departure transit sighting at initiation (enabling standard pursuit without revealing the destination early); if **either departure or arrival** was detected, upon completion `hqRevealed` **remains `true`** at the new destination and Hegemony receives the disclosed-HQ destination sighting at completion |
       | **Victory Impact** | Exposed-HQ instant defeat requires `hqRevealed === true` AND `insurgentControlledPlanetCount === 0` simultaneously |

   - **Secrets, Events, Assignments & Atrocities:** Normal secret reveal at **start of opposing search phase during Insurgent player turn** (orbital-intelligence traits/objects resolve strictly here—never mid-movement); public non-recycling Galactic Events expiring at game-turn end; **Strategic Assignments** (**14-card baseline queue** privately prearranged, active card permits free cross-movement between its 2 named provinces, units outside named provinces restricted to systems containing provincial capital / star-faring homeworld / central government seat, local & emergency movement exceptions, deck reconstruction on exhaustion; **restrictions remain in force through the remainder of the Game Turn in which HQ disclosure occurs**, lifting at the next Game Turn's Strategic Assignment Stage); **Atrocities** (event-triggered during either side's missions, 1 per opportunity, location & revealed-HQ rules, unit capability tags `devastate_environ` vs. `destroy_planet`, separate effect tables for military losses, mission interruption, wounds, backlash, persistent suppression, and irreversible planet destruction).
   - **Victory Conditions (`VictoryConditionAST`):**
     - *Tiers 1–2:* Scenario-declared `instantPredicates`, `endOfGameScoring` with closed `ScoringMetric` schedules & explicit `deadlineScoreThreshold` distinct from `tieBreaker`, capped `±1 VP` for dual-symbol Field Reconnaissance completion, temporal `game_turn_compare` / `checkpoint_is` / `named_planets_controlled_by` predicates, and total `terminalPrecedence`.
     - *Tier 3 Galactic Baseline:* Running reversible Insurgent territorial VP (`Central Seat / First-Province Capital = 5`, `Other Provincial Capital = 4`, `Star-Faring Homeworld = 3`, `Standard Planet = 1`), **victory threshold `>= 26 VP` evaluated at the end of every Hegemony Player Turn** (Hegemony wins if `< 26 VP` at end of Game Turn 20); Hegemony instant victories: (1) all Insurgent characters eliminated and/or captured at any time, OR (2) **exact conjunction**: `hqRevealed === true` **AND** `insurgentControlledPlanetCount === 0` (HQ disclosure alone is **never** automatic victory). Deterministic `terminalPrecedence`: `instant_all_operatives_neutralized > instant_exposed_hq_zero_planets > insurgent_territorial_threshold > turn_deadline_hegemony`.

### 3.4 Explicit Baseline Rulings & Errata/FAQ Regression Obligations

**Three Historical Ambiguity Defaults:**
1. Stationary orbital interception: `allowStationaryOrbitalInterception: true` (`standard` default; toggleable in `RulesetConfig`).
2. Newly purchased unit deployment: `purchaseDeploymentMode: "tier_source_specific"` (`standard` default: surface environ by default; off-map reinforcements follow route entry; conditional orbital deployment only where explicitly authorized by tier/source).
3. Orbital-intelligence possession classification: Selected by `ruleset.corrections.possessionClassification` through `classificationByProfile` (`faq`: `"object"`; `as_printed`: `"companion"`).

**Mandatory Errata & FAQ Regression Suite (`starcell-engine/tests/rules/`):**
Every ruling below carries an independent `requirementId` and dedicated automated test: (1) detection table special marker at Evasion 1 / roll 1; (2) operative combat capture markers across the `+7..+10` differential column; (3) original wild-environ encounter profile with `combat 6 / endurance 4`; (4) characters in space transferring to/accompanying military units they started the turn stacked with; (5) orbital detection posture/strength rules (Level 1–2 retain exceptional outcomes, Level 0 downgrades to `D`, `down`/absent needs `5` strength, `+1` leftward shift per extra `3` strength, interceptors excluded); (6) orbital secret intelligence resolving strictly post-movement at opposing-search start (cannot inform same-phase moves); (7) uncontested departure clearing detection; (8) all-in military search reveal vs. specialist ambush on character search; (9) aborted Diplomacy/Coup & Charter Petition / Mandate never causing rebellion; (10) start-of-insurgent-missions atomic possession transfer window; (11) companion hiding-exclusion vs. passenger-capacity inclusion; (12) owner-only piloting (`navigation >= 1`); (13) voluntary PDB reduction; (14) Pacify Uprising on `insurgent_state`; (15) consumable `expended_to_pool` vs. detected same-planet disable sole-combatant victor choice; (16) scanner doubly-suppressed Level 0 `down` (`10` orbital strength threshold); (17) hushfield dampener flat `+4` stealth vs. multiple searchers; (18) capital-loss PDB lockout; (19) unpaid elite veteran-replacement-or-removal; (20) prisoner healing vs. interrogation exclusivity; (21) defeated unique creature non-recurrence; (22) archive-discovered trap total removal.

### 3.5 Typed Variant Coverage Matrix (`RulesetConfig`)

| Variant Flag | Type | Default (`standard`) | Applicable Tiers | Profile Membership | Dependencies / Conflicts & Distinguishing Semantics | Regression Test ID |
|---|---|---|---|---|---|---|
| `persistInspectedMobileVisibility` | `boolean` | `false` | T1–T3 | `optional_balance` | None | `VAR-OB-01` |
| `alternateControlConversion` | `boolean` | `false` | T1–T3 | `optional_balance`, `extended_overhaul` | Retains end-of-Hegemony-Player-Turn checkpoint; changes **eligibility** to require Insurgent-only military occupation and removes PDB posture prerequisite (tests: Insurgent-only+PDB `down` → converts; empty+PDB `up` → no conversion; mixed → no conversion) | `VAR-OB-02` |
| `rebellionPropagationEligibility` | `boolean` | `false` | T2–T3 | `optional_balance` | Requires Province domino | `VAR-OB-03` |
| `restrictEmergencyCrossProvinceMove` | `boolean` | `false` | T3 | `optional_balance` | Requires Strategic Assignments | `VAR-OB-04` |
| `disableExposedHqInstantDefeat` | `boolean` | `false` | T3 | `optional_balance` | Requires `hqMode !== "disabled"` | `VAR-OB-05` |
| `permanentOperativeEliminationWithCappedSubs` | `boolean` | `false` | T1–T3 | `extended_overhaul` | None | `VAR-EO-01` |
| `largeBattleCasualtyScaling` | `boolean` | `false` | T1–T3 | `extended_overhaul` | None | `VAR-EO-02` |
| `unitDependentSquadGeneration` | `boolean` | `false` | T1–T3 | `extended_overhaul` | None | `VAR-EO-03` |
| `diceBasedMissionResolution` | `boolean` | `false` | T1–T3 | `extended_overhaul` | Replaces standard bonus draws | `VAR-EO-04` |
| `expandedMissionEventsAndAbortShield` | `boolean` | `false` | T1–T3 | `extended_overhaul` | None | `VAR-EO-05` |
| `alternateLandingBlockadeEligibility` | `boolean` | `false` | T2–T3 | `extended_overhaul` | None | `VAR-EO-06` |
| `shipOffenseInDefensiveEncounters` | `boolean` | `false` | T2–T3 | `extended_overhaul` | None | `VAR-EO-07` |
| `unifiedOrbitalBattlesAndPdbParticipation` | `boolean` | `false` | T2–T3 | `extended_overhaul` | Two-branch non-conflicting unified orbital battle override (max 1 combat/box/segment; Branch A with interception stack formed runs mandatory unified fleet battle + defending `up` PDB aid, no Step 4 PDB attack; Branch B without interception offers optional unified fleet battle + PDB aid or Step 4 PDB attack) | `VAR-EO-08` |
| `alternateHomeworldPropagation` | `boolean` | `false` | T2–T3 | `extended_overhaul` | Requires `populationHomeworlds` | `VAR-EO-09` |
| `expandedSovereignActivationAndPolitics` | `boolean` | `false` | T2–T3 | `extended_overhaul` | Includes control-state eligibility, political shifts & assassination visibility | `VAR-EO-10` |
| `revisedSecretsAndEvents` | `boolean` | `false` | T3 | `extended_overhaul` | None | `VAR-EO-11` |
| `distributedMilitiaRecruitment` | `boolean` | `false` | T3 | `extended_overhaul` | Galactic-only (applies strictly to Tier 3 Galactic Resource purchases) | `VAR-EO-12` |
| `revisedAtrocityTargetingAndDestruction` | `boolean` | `false` | T3 | `extended_overhaul` | None | `VAR-EO-13` |
| `graduatedEndgameWithoutInstantVictory` | `boolean` | `false` | T3 | `extended_overhaul` | Disables instant victories; supersedes `disableExposedHqInstantDefeat` | `VAR-EO-14` |

---

## 4. Opponent AI Architecture (`starcell-engine/engine/ai/`)

### 4.1 Non-Breaking `PlayerAgentV2` Contract, Deterministic Save/Restore & Fault Handling

Introduced alongside a V1 adapter (`adaptV1Agent`) via ADR 0004:

```ts
export interface WorkBudget {
  readonly maxBeliefParticles: number;    // 256..2048 stratified by HQ state
  readonly maxSearchWorlds: number;       // 0 (Novice) | 8 (Standard) | 24 (Veteran) | 48 (Expert)
  readonly maxSearchNodes: number;        // 64 | 250 | 700 | 1400
  readonly maxRollouts: number;           // 0 | 120 | 350 | 700
  readonly maxSimSteps: number;           // hard cap across ALL step() calls: 0 | 300 | 900 | 2000
  readonly beamWidth: number;             // 1 | 8 | 16 | 32
}

export interface ObserveContext {
  readonly rngForEvent: (eventSeq: number) => AgentRng; // H(agentSeed, "belief", eventSeq, sampleIndex)
  readonly work: Pick<WorkBudget, "maxBeliefParticles">;
}

export interface AgentDecisionContext {
  readonly rng: AgentRng;                 // H(agentSeed, "decide", roleObsSeq, promptOrdinal, sampleIndex)
  readonly work: WorkBudget;              // deterministic primary compute cap (enforced via maxSimSteps/nodes)
  readonly signal: AbortSignal;           // cooperative interactive watchdog (disabled in CI/Arena)
  readonly onBestAction?: (action: ActionPayload) => void; // streamed anytime best-so-far to host
  readonly traceSink?: (trace: AiDecisionTrace) => void;   // host-private diagnostic sink
}

export interface DecisionResult {
  readonly action: ActionPayload;
  readonly workConsumed: number;          // exact simSteps consumed
  readonly planAfter: TurnPlan | null;
}

export interface DecisionRecord {
  readonly obsSeq: number;                // interleaving order for deterministic fold
  readonly promptOrdinal: number;
  readonly action: ActionPayload;
  readonly workConsumed: number;
  readonly aborted: boolean;
  readonly planAfter: TurnPlan | null;    // null when aborted === true
}

export interface PlayerAgentV2 {
  readonly contractVersion: 2;
  readonly id: string;
  readonly role: Role;
  init(publicRules: PublicRules, roleSetup: RoleSetup, profile: AiProfileConfig): void;
  observe(batch: ObservationBatch, ctx: ObserveContext): void; // invoked both on-turn AND off-turn
  decide(request: DecisionRequest, ctx: AgentDecisionContext): Promise<DecisionResult>;
  snapshot(): AgentSnapshot;              // host-private { agentVersion, rulesHash, obsSeq, stateHash, payload }
  restore(
    snapshot: AgentSnapshot,
    tail: ObservationBatch,
    tailDecisions: readonly DecisionRecord[],
    ctx: ObserveContext,
  ): void;
}
```

- **Exact Deterministic Rebuild, Batch-Partition Invariance & Replay Semantics:** Host-private save files persist `agentSeed`, turn-boundary `AgentSnapshot`, and per-decision `DecisionRecord[]` (ordered cleanly with `ObservationEvent[]` by `obsSeq`). Because `ObserveContext.rngForEvent(eventSeq)` forks per individual event `seq`, belief updates are invariant to how transport batches are grouped. Full state rebuild is `fold(observations, decisionRecords)`; CI proves `continuousPlay === snapshotPlusTail === fullRebuild` (identical hash and next action). **Replays apply recorded actions from the authoritative log and never re-run AI.**
- **Non-Looping Watchdog Recovery & Raw Fault Accounting:** During `decide()`, the Web Worker streams each improved valid best-so-far action via `onBestAction`. On an interactive hard timeout, the host terminates the worker, immediately submits the last valid streamed action (or a deterministic 1-ply fallback if none exists), persists `DecisionRecord { aborted: true, planAfter: null }`, logs a **raw agent fault**, rebuilds the worker cleanly for future turns, and **never retries the timed-out prompt at the same budget**. Arena tracks raw agent faults *before* fallback masking; raw fault rate must be `0`.
- **Platform Determinism & Timing Side-Channel Defense:** Decision arithmetic uses quantized fixed-point/lookup tables (avoiding engine-dependent `Math.exp`/`Math.log` drift); parallel rollouts merge strictly by `sampleIndex`; `AiDecisionTrace` hashes exclude wall-clock timing; interactive UI enforces a fixed public-segment deadline (`releaseAt = segmentStart + dwellFloorMs`, cancelling unfinished worker work at `workerCutoff = releaseAt - reservedFallbackBudgetMs`, independent of actual compute time or playback speed) per [UI_UX_SPEC.md](UI_UX_SPEC.md) §3.3 so pause duration cannot leak concealed strength.

### 4.2 Module 1 — Rigorous Markov Bayesian `BeliefTracker` (Symmetric for Both Roles)

1. **Hegemony Hidden-HQ Exact Markov Filter:**
   - **Markov State:** Tracks `x = (site | "destroyed", inTransitDestination | null, cooldownRemainingPlayerTurns, lastRelocationCompletion | null, interruptedState, unobservedRelocationDebits)` in both the discrete HQ filter and `BeliefParticle` (with `"destroyed"` as an absorbing state retiring HQ relocation transitions once HQ destruction is publicly observed, and `unobservedRelocationDebits` tracking private relocation spending—resetting to `0` at each Tier 2 Province Game Turn end when unspent Force Points expire—so `determinize()` never grants the Insurgent resources already spent)—combining `lastRelocationCompletion` with Hegemony's immutable timestamped intel-gain log recovers the exact post-relocation gain count (`0..8`) and active planet exclusion set so transit duration, cooldown, private resource balance, and 9th-gain disclosure likelihoods strictly obey the Markov property.
   - **Placement-Time Prior:** Uniform over all sites legally eligible *at placement time* (never retroactively zeroing a site merely because Hegemony troops later entered it).
   - **Predict-Update Step:** On every relocation initiation/completion window (`hqMode === "relocatable_extension"`), mixes transition kernel `T(x → x')` with a uniform `ε`-floor (`ε >= 0.05`) over all legal destinations plus `stay`, propagating every particle's HQ state through the identical transition:
     $$b'(x') \propto L(o \mid x') \cdot \sum_{x} T_{\varepsilon}(x \to x')\, b(x)$$
   - **Rules-Faithful Likelihoods `L(o | x')`:** Ordinary unsuccessful operative searches have likelihood ratio `1.0` in `fixed_baseline` (do not eliminate HQ candidates); in `relocatable_extension`, a failed public-legality **HQ Sweep** (`negative_hq_search(environ, publicSearchStrength)`) applies exact likelihood **`L(fail | HQ at environ) = 1 - P(success | publicSearchStrength, environ.searchModifier, environ.hidingCapacity + hqConcealmentModifier)`** (and `1.0` for all other sites); a Control-Checkpoint-timed `detected_transport_arrival(destinationPlanetId)` concentrates likelihood (`L = 1` on HQ-eligible environs of `destinationPlanetId`, `0` elsewhere) while preserving `hqRevealed === false` for a previously unrevealed HQ; timestamped intel exclusions `("not at planet P as of turn t")` constrain `b` strictly at timestamp `t` and naturally decay via `T_ε` when relocation windows elapse; activity likelihood derives from an explicit opponent-policy model with an `ε`-uniform floor (`ε >= 0.05`) preventing decoy collapse.
2. **Stratified Joint Conditional Unit Particle Filter:**
   - Maintains `maxBeliefParticles` (`256`–`2,048`, stratified across HQ states) respecting exact remaining public force-pool totals.
   - Resamples when `ESS < N / 2`, rejuvenates via constraint-preserving unit-swap MCMC moves (using `ObserveContext.rngForEvent(eventSeq)`), and rebuilds via deterministic constraint sampling while logging a `beliefFault` metric on zero survivors.
3. **Rules-Faithful Deck & Secret Counting:** Action Deck counts strictly **within the current environ's draw sequence** from cards visible to that role, resetting on environ reshuffle; Galactic Events & Planetary Secrets count from publicly observed non-recycling draws/removals.
4. **Symmetric Insurgent Belief Tracker (R10):** Models hidden Hegemony unit strengths, Strategic Assignment queue probabilities, AND a **second-order estimate of Hegemony's HQ posterior** (`b_est_hegemony(HQ)`) driving proactive relocation triggers.
5. **Opponent Archetype Mixture:** Bounded Bayesian mixture over declared archetype policies (`iron_garrison` / `hunter_killer` / `political_technocrat` / `shadow_cell` / `mass_uprising` / `strike_vanguard`), reset every match, capped at `maxShift <= 0.15`.
6. **Conditional Calibration Gates:** Evaluated separately on **informative trajectories** (≥ 1 non-trivial HQ observation: log-loss strictly `< uniform`, `ECE <= 0.08`, 90% credible-set coverage `>= 88%`) and **uninformative trajectories** (log-loss within `±0.02` of uniform), gated only where `hqMode !== "disabled"`.

### 4.3 Module 2 — Unified Win-Probability Utility, 3-Layer Planner & Worked Turn Example

**Unified Utility (`V(s) ∈ [0, 1]`):** Every evaluator and leaf speaks **estimated win probability** under the active scenario's `VictoryConditionAST`. Shipped baseline weights are trained strictly on **synthetic sandboxes** (preserving R4) via reproducible logistic regression over self-play trajectories. Search valuation uses **Value of Information (VoI)** in win-probability units:
$$\text{VoI}(\text{search}) = \mathbb{E}_{o}\left[\max_{a'} V(s, b(\cdot \mid o), a')\right] - \max_{a} V(s, b, a) - \text{RiskCost}_{\Delta V}(\text{reveal, combat})$$
Personality profiles either apply action-selection preferences strictly within the tier's regret cap (`ΔV <= 0.005` at `Expert`) or undergo independent post-hoc Platt/temperature recalibration gated at `ECE <= 0.08`.

```text
+-----------------------------------------------------------------------+
| Layer 1: Strategic Macro Allocator (Turn / Stage Boundaries)          |
| - Province/Planet Threat & Domino Heatmaps (in ΔV units)              |
| - Compulsory Upkeep Solver (protecting Elites & Level-2 PDBs first)   |
| - Capital Protection, PDB Posture & Force/Resource Allocation         |
| - HQ Relocation Trigger (when Insurgent 2nd-order risk > threshold)   |
+-----------------------------------+-----------------------------------+
                                    | Produces persistent TurnPlan
                                    v
+-----------------------------------------------------------------------+
| Layer 2: Operational Task & Portfolio Planner (Phase / Sub-Phase)     |
| - Group-Synergy Mission Portfolio Beam Search (Hungarian matching as  |
|   initial seed — or upper bound when pair values use max team value — |
|   into B=8..32 beam modeling diplomat+bodyguard & pilot couplings)    |
| - Atomic Start-of-Phase Possession/Pilot Assignment Optimizer         |
| - VoI Search Planner (for Opposing Search phase; models all-in reveal |
|   & automatic character-searcher detection accurately)                |
| - Sequential Orbital Interception Reserve Optimizer                   |
| - Candidate Pruning (Top-M + pass/withhold + every category, >=95%    |
|   recall against deep reference oracle on fixed position corpus)      |
+-----------------------------------+-----------------------------------+
                                    | Top-M Legal Candidates
                                    v
+-----------------------------------------------------------------------+
| Layer 3: Tactical Information-Set Search (Critical Decision Prompts)  |
| - MO-ISMCTS (separate observer trees per acting player's info set) at |
|   hidden-move subgames; SO-ISMCTS (searching player's info set) for   |
|   fast single-observer lookahead (documenting opponent-node fusion    |
|   limits). Worlds sampled from posterior with weight 1 (no double     |
|   counting!); opponent-policy reach weights applied ONLY to simulated |
|   opponent actions AFTER the search root; bounded by maxSimSteps      |
| - Exact EnumeratingChanceSource Expectimax for 1–2 ply dice/table EV  |
| - Regret Matching (CFR-lite) for simultaneous commits & strictly      |
|   mixed HQ placement / relocation destination / strategic assignments |
+-----------------------------------------------------------------------+
```

#### Persistent `TurnPlan` (Spanning Following Opposing Turn) & 4-Level Repair Ladder
```ts
export interface TurnPlan {
  readonly id: string;
  readonly basisSeq: number;
  readonly objectives: readonly StrategicObjective[];
  readonly steps: readonly PlannedStep[];
  readonly deferredReactions: readonly PlannedStep[]; // e.g., planned searches in upcoming Opposing Search phase
  readonly reserved: readonly ResourceClaim[];
  readonly invalidateOn: readonly EventPredicate[];
}
```
1. **Level 1 — Continue:** Preconditions hold → emit next micro-action.
2. **Level 2 — Step Repair:** Localized disruption (single landing blocked, minor drift) → re-solve single step within reserved resources.
3. **Level 3 — Operational Re-Plan:** Detection, orbital interception, pilot wounded, unexpected mission interrupt → re-run Layer 2 with hysteresis margin `ΔV >= 0.015` and within-phase cycle rejection.
4. **Level 4 — Macro Re-Plan:** Capital threatened/lost, rebellion cascade, major galactic event, or HQ posterior shift `KL(b' || b) > 0.25 nats` → re-run Layer 1.
5. **Nested Reactions:** Reaction windows execute as nested tactical sub-decisions without discarding the parent `TurnPlan`.

#### Worked Example Turn (Rules-Compliant Flow: Events → Belief → Plan → Interrupt → Repair → Deferred Opposing Search)
1. **Observation Ingestion (`observe`):** During Insurgent Player Turn (Tier 2 Province, `hqMode: "relocatable_extension"`), Hegemony receives `ObservationBatch` (`seq 41..43`): `[detected_transport_departure(sys_03.planet_1), negative_hq_search(sys_05.planet_2.env_2, strength=6), uprising_triggered(sys_05.planet_1)]`.
2. **Belief Update (`BeliefTracker`):** Updates Markov HQ state `b(site | "destroyed", inTransit, cooldownRemainingPlayerTurns, lastRelocationCompletion, interrupted, unobservedRelocationDebits)` via `T_ε`, applies exact failed-search likelihood `L(fail | HQ at sys_05.planet_2.env_2) = 1 - P(success | strength=6, environ.searchModifier, hidingCapacity + hqConcealmentModifier)` to downweight `sys_05.planet_2.env_2`, and applies opponent-policy activity likelihood (`ε >= 0.05` floor) around `sys_03`/`sys_05`; updates stratified conditional hidden-unit particles (`ObserveContext.rngForEvent(seq)`); checks `ESS >= N/2`.
3. **Macro & Operational Planning (`Layer 1 → Layer 2`):** Hegemony Player Turn begins. Layer 1 flags `sys_05.planet_1` as top priority (`ΔV = +0.09`): it is **`in_rebellion`** with PDB `up` and no Hegemony military presence (Hegemony's searching force is on neighboring `sys_05.planet_2`), so if `sys_05.planet_1` ends this Hegemony Player Turn uncontested it converts to **`insurgent_state`** and triggers an Insurgent-control domino check! Layer 2 builds `TurnPlan` (`basisSeq: 44`): (Step 1) jump interceptor stack `F2` + garrison carrier to `sys_05` orbit, (Step 2) land garrison on `sys_05.planet_1` (directly preventing the `in_rebellion` → `insurgent_state` conversion) and position counter-insurgency operative in `sys_05.planet_1.env_1` unstacked from military so character search remains eligible, (Step 3 — **`deferredReactions`**) reserve a conditional search evaluation for the **next Insurgent Player Turn's Opposing Search phase** if detected, unaccompanied targets remain in `sys_05.planet_1.env_1`, while holding `F1` at `sys_02` to protect the provincial capital.
4. **Interrupt Trigger:** On Step 1 orbital arrival, Insurgent declares legal **orbital interception** against `F2` (`ObservationEvent seq 46`).
5. **Repair & Tactical Search (`Layer 3`):** Nested space-combat prompt triggers Layer 3 `MO-ISMCTS` + `EnumeratingChanceSource` over `maxSearchWorlds` belief-consistent `SimState` particles (weight 1 from posterior, strictly bounded by `maxSimSteps`), choosing whole-unit casualty fulfillment that preserves carrier transport capacity so the garrison can still land. After combat resolves, Level 3 Operational Repair adjusts Step 2 landing deployment cleanly.
6. **Next Insurgent Player Turn — Opposing Search Prompt:** When the Insurgent Turn reaches the **Opposing Search phase** (where Hegemony is the legal searcher), `TurnPlan.deferredReactions` activates; confirming detected unaccompanied Insurgent operatives remain in `sys_05.planet_1.env_1`, Hegemony computes exact `VoI` comparing character search (automatic searcher detection cost) vs. all-in military search (revealing all friendly units in `sys_05.planet_1.env_1`) and executes the highest-`ΔV` legal search.

### 4.4 Difficulty Tiers (Calibrated Regret-Capped Softmax) & Anti-Exploit Defenses

| Tier | Belief Model | Operational Planner | `WorkBudget` (`belief` / `worlds` / `nodes` / `rollouts` / `simSteps` / `beam`) | Decision Policy (Equilibrium-Mixed Nodes Exempt) |
|---|---|---|---|---|
| **Novice** | Bounded-attention marginal EV (never erratic `K=1`) | Greedy single-pass | `256` / `0` / `64` / `0` / `0` / `1` | Softmax `τ = 0.03`, regret cap `ΔV <= 0.06` (mixed HQ placement/relocation) |
| **Standard** | Full Bayesian Markov HQ + force-pool counts | Beam (`B = 8`) | `512` / `8` / `250` / `120` / `300` / `8` | Softmax `τ = 0.01`, regret cap `ΔV <= 0.03` (mixed HQ placement/relocation) |
| **Veteran** | Full Bayesian + stratified particles + within-environ deck | Beam (`B = 16`) + possession opt. | `1024` / `24` / `700` / `350` / `900` / `16` | Softmax `τ = 0.004`, regret cap `ΔV <= 0.01` (mixed HQ/relocation/commits) |
| **Expert** | Full Bayesian + bounded opponent archetype mixture | Beam (`B = 32`) + joint portfolio/intercept | `2048` / `48` / `1400` / `700` / `2000` / `32` | Argmax on sequential moves (`ΔV <= 0.005` personality cap or recalibrated); **strictly mixed** on HQ placement, HQ relocation destination & simultaneous commits |

- **Solved Micro-Game CI Gates:** (1) **Strategy-Fusion Trap** (`>= 95%` optimal choice — `Standard`, `Veteran`, `Expert`), (2) **Paid-Scouting VoI Problem** (`>= 95%` optimal choice — `Standard`, `Veteran`, `Expert`), (3) **Matching-Pennies Simultaneous Commit** (exploitability `<= 0.02` — `Veteran` & `Expert`, where regret matching is enabled).
- **Anti-Exploit & Stalemate Suite:** Scripted exploiters (bait/decoy spam, stalling, HQ-shuffle loops, reload-probing) capped at `<= 25%` (`Veteran`) / `<= 15%` (`Expert`); no-progress stalemate rate gated at `<= 5%`.
- **Layer 3 Search Throughput Target:** Measured **exclusively on Layer 3 search prompts** on `examples/galactic-stress-sandbox/` (Node 22), `Expert` (`maxSimSteps: 2,000` at `<= 75 µs/step`) achieves median `<= 200 ms`, `P95 <= 350 ms`, `P99 <= 500 ms`.

---

## 5. Phased Implementation Roadmap (Cross-Repo Synchronized)

### Phase 0 — Governance Sync, Requirements Inventory & Lore Completion (`freehold-protocol` Complete; Engine Governance Tracked in `starcell-engine`)
- **`starcell-engine` Deliverables:**
  - [ ] Fix `DATA_CONTRACT.md` (`defaultPerspective` → `defaultPlayerRole`, add `data/possessions/`), sync `starcell-engine/docs/IMPLEMENTATION_PLAN.md`, and publish **ADR 0003** (Phase 1 Star System vertical slice) and **ADR 0004** (schema `0.2.0`, `ObservationEvent`, `PlayerAgentV2`, `RulesState`/`ChanceSource`, and amending ADR 0002's `GameHost` boundary while preserving host-internal monotonic revisions).
  - [ ] Publish initial auditable `REQUIREMENTS_INVENTORY.json` (independent IDs for all baseline rules, errata, FAQ rulings, table corrections, and variant amendments).
  - [ ] Upgrade `check-clean-room` with explicit `--mode engine | campaign` and **exact repo-relative path-scoped allowlists**:
    - `--mode engine`: allowlists strictly exact normalized paths `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `docs/ARCHITECTURE.md`, `docs/DATA_CONTRACT.md`, `docs/IMPLEMENTATION_PLAN.md`, `docs/CLEAN_ROOM_AND_LEGAL.md`, `docs/ADR/0001-clean-room-separation.md`, `docs/ADR/0002-typescript-web-pvp-ready-stack.md`, `docs/ADR/0003-phase1-star-system-vertical-slice.md`, `docs/ADR/0004-phase2-schema-v020-agent-v2-and-tiers.md` (zero wildcards; backed by negative regression tests proving sibling filenames and nested paths are NOT exempted; strictly scans `engine/`, `schemas/`, `examples/`, `tests/`, `scripts/`, and all other docs for both third-party IP and pack-generated identifiers).
    - `--mode campaign`: allowlists strictly `docs/CLEAN_ROOM_AND_LEGAL.md` and `CONTRIBUTING.md` (for prohibited-IP policy text only) and exempts the pack's own manifest `id`/`name`, enforcing 0 third-party IP matches across `campaign.json`, `README.md`, `AGENTS.md`, `data/**`, `docs/LORE_BIBLE.md`, `docs/CAMPAIGN_DESIGN.md`, `docs/IMPLEMENTATION_PLAN.md`, `assets/**`, and `tests/**`.
  - [x] Add reusable CLIs: `check-provenance`, `sanitize-svg`, `check-deck-balance` (live and invoked by `.github/workflows/ci.yml`).
- **`freehold-protocol` Deliverables:**
  - [x] Repo scaffold, MIT license, `CLEAN_ROOM_AND_LEGAL.md`, `assets/SOURCES.md`, starter `campaign.json`.
  - [x] Synchronize `docs/CAMPAIGN_DESIGN.md`, `docs/LORE_BIBLE.md`, `README.md`, `data/scenarios/README.md`, `scripts/README.md`, and `tests/README.md` with §2.1 & §2.2.
  - [x] Complete `docs/LORE_BIBLE.md` (original names, iconography guide, political geography, species/polity archetypes, concise style guide for Scenarios 1–3).
  - [x] Add `starcell-engine.lock.json` and `.github/workflows/ci.yml` invoking pinned `starcell-engine` CLIs.

### Phase 1 — Milestone 1A Core + Tier 1 Star System Rules + Scenario 1 ("First Spark")
**Entry Gate:** Publish normative `starcell-engine/docs/plans/phase-1-star-system-plan.md` (incl. mission-by-mission acceptance matrix) + Tier 1 entries in `REQUIREMENTS_INVENTORY.json` before coding rules modules.
**Exit Gate:** `RandomLegalAgent` and baseline heuristic driver pass ≥ 50 fixed-seed smoke games on Scenario 1 (0 crashes/loops, 100% deterministic replay), 100% Tier 1 traceability tests pass, and both repos pass PR CI.

- **`starcell-engine` Deliverables:**
  - [ ] **Milestone 1A (Foundational Core — Built First):** Publish `OBSERVABILITY_MATRIX.md`; implement `PlayerSession`, `ObservationEvent`/`ObservationBatch`, `WireDecisionRequest`/`DecisionRequest`, opaque `decisionToken` + simultaneous barrier slots, domain-split 256-bit host PRNG, isolated opaque `AgentRng` (per-event belief domain + `promptOrdinal` decision domain), generic branded `step<S extends RulesState>` / `SimState` / `ChanceSource` / `determinize()` (with projection-consistency property test), `LegalActionSpace`, `PlayerAgentV2` + V1 adapter, `RandomLegalAgent`, baseline heuristic driver, import-isolation lint, and the **Reference-Projector Noninterference & 11-Vector Leak-Mutation Suite**.
  - [ ] **Schema `0.2.0` & Loader Hardening:** Publish all 11 domain/common schemas + `campaign-manifest.schema.json` (12 total, `0.2.0`); harden `engine/loader`; upgrade `examples/minimal-sandbox/` and tag `v0.2.0-alpha.1`.
  - [ ] **Tier 1 Star System Rules & Traceability:** Complete Tier 1 phase FSM, nested-interrupt golden trace, exhaustive control-table & invalid-state tests, all Tier 1 rules & errata tests (`100%` Tier 1 requirement coverage), and tag `starcell-engine@v0.2.0-beta.1`.
- **`freehold-protocol` Deliverables:**
  - [x] Upgrade `campaign.json` to `schemaVersion: "0.2.0"` with SemVer-compatible `"engineVersion": ">=0.2.0-alpha.1 <1.0.0"` pinned to `starcell-engine@v0.2.0-alpha.1` for schema validation, then re-pin `starcell-engine.lock.json` to `starcell-engine@v0.2.0-beta.1` once Tier 1 rules land for headless Scenario 1 smoke runs (updating `campaign.json`'s `engineVersion` range alongside each pre-1.0 milestone pin).
  - [x] Author **Scenario 1 ("First Spark")**: 1 active star system with **exactly 3 active planets** (6 terrain specializations mapped to `urban`/`wild`/`special`, PDBs, loyalties), faction definitions, 6–8 Freehold operatives, 4–6 Directorate commanders/agents, original possessions & transports (`data/possessions/`), starter military units, Tier 1 missions, balanced original Action Deck & encounters (including `combat: 6, endurance: 4` wild encounter), and `data/scenarios/scn_first_spark.json`, `scn_kestrel_flashpoint.json`, `scn_first_spark_classic.json`, and `scn_kestrel_flashpoint_classic.json`.
  - [x] Create sanitized original SVG crests, unit icons, and star-system chart (`assets/`), logging 100% in `assets/SOURCES.md`.

### Phase 2 — Tier 2 Province + Tier 3 Galactic + Variants + Scenario 2 ("Rim Corridor")
**Entry Gates:** Publish normative `RULES_SPEC_T2.md` before 2A, `RULES_SPEC_T3.md` before 2B, and `RULES_SPEC_VARIANTS.md` before 2C (each with mission-by-mission acceptance matrices & full `REQUIREMENTS_INVENTORY.json` mappings).
**Exit Gate:** 100% Tier 1–3 + Variant traceability tests pass; `RandomLegalAgent` & baseline heuristic pass ≥ 50 fixed-seed smoke games on Scenario 2 (`hqMode: "relocatable_extension"`).

- **`starcell-engine` Deliverables:**
  - [ ] **Milestone 2A (Province Tier + Opt-In Relocatable HQ):** Full Province phase FSM (incl. stationary orbital interception window), hyperjump/drift, orbital detection posture/strength rules (`5` base, `+3`/shift, interceptors excluded), orbital interception/space combat/raking/transport/landings/fleet-detachment/determined assault (attacker-only, `>= 3` strength/unit, 2-column shift, doubled losses both sides)/orbit reorganization, Province force points, 3-family star-faring domino (incl. `>= 2`-space single Diplomacy/Coup trigger), sovereigns, homeworld/royalty, repair, bonus-only orbital prisoner rescue, and normative `relocatable_extension` HQ subsystem (§3.3 #9).
  - [ ] **Milestone 2B (Galactic Tier):** 4-player-turn Galactic FSM, Galactic setup sequence, Galactic Events, taxation (`full`/`reduced`/`waived`, capital/central-seat loss)/compulsory maintenance/caps (`99`/`199`)/elite replacement-or-removal/capital-loss PDB lockout/`urban`-`wild` purchase-type rule, `fixed_baseline` HQ (up to 2 exclusions/intel, 9th-gain disclosure, PDB restore vs. upgrade disclosure, HQ destruction resource wipe), Planetary Secrets (opposing-search-start reveal + archive trap removal), 14-card Strategic Assignments (lifted after disclosure game-turn ends), Atrocities, role-specific Galactic missions, and `26 VP` / exposed-HQ conjunction victory rules.
  - [ ] **Milestone 2C (Typed Variants):** All 19 `optional_balance` & `extended_overhaul` flags (§3.5) with isolated regression suites (`VAR-OB-01..05`, `VAR-EO-01..14`).
- **`freehold-protocol` Deliverables:**
  - [x] Author **Scenario 2 ("Rim Corridor")**: full regional province (10–15 systems, provincial capital, star-faring polities, sovereigns, expanded rosters/fleets/possessions, `hqMode: "relocatable_extension"`).
  - [x] Author complete original Action Deck, Galactic Events Deck, Planetary Secrets pool, unique creatures, and local populace profiles (`data/events/` & `data/galaxy/`), validated via pinned `validate-campaign` & `check-deck-balance`.

### Phase 3 — Dual-Side Opponent AI, Synthetic Galactic Stress & Scenario 1–2 Balance
**Exit Gate:** Both AIs pass noninterference/leak-mutation proofs, 0 raw faults over ≥ 1,000 games, micro-game thresholds, conditional belief calibration, anti-exploit caps, shipped-budget pre-registered SPRT ladder, synthetic stress Layer 3 latency (`P95 <= 350 ms`, `P99 <= 500 ms`), and Scenario 1–2 TOST balance equivalence.

- **`starcell-engine` Deliverables:**
  - [ ] **Milestone 3A (Hegemony AI):** Markov `BeliefTracker` (`site | "destroyed", inTransit, cooldownRemainingPlayerTurns, lastRelocationCompletion, interrupted, unobservedRelocationDebits`), synthetic-trained `StrategicEvaluator` + VoI, persistent `TurnPlan` (with `deferredReactions`) + 4-level Repair Ladder, Layer 1–3 (`MO-ISMCTS`/`SO-ISMCTS`, `EnumeratingChanceSource`, regret matching, `maxSimSteps` enforcement), 4 tiers (`Novice`–`Expert`), 3 personalities.
  - [ ] **Milestone 3B (Insurgent AI):** Symmetric second-order belief tracker, mixed-strategy HQ placement & relocation destination policy, atomic start-of-phase possession/pilot optimizer, group-synergy beam mission portfolio planner, 4 tiers, 3 personalities.
  - [ ] **Milestone 3C (Headless Arena & Stress Sandbox):** `scripts/run-arena.ts` with paired-seed pre-registered SPRT, per-role ratings, TOST balance, conditional belief calibration, anti-exploit suite, ID-renaming invariance, and **`examples/galactic-stress-sandbox/`** (4 provinces, 40+ planets).
- **`freehold-protocol` Deliverables:**
  - [x] Add declarative Arena benchmark configs (`tests/balance/first-spark.json`, `tests/balance/star-system-classic.json`, `tests/balance/rim-corridor.json`).
  - [ ] Run `N >= 1,300` paired-seed Arena balance sweeps per scenario at shipped budgets across multiple personalities + scripted exploiters and tune scenario balance.

### Phase 4A — Playable Web UI, Web Worker AI, Save/Load & Replay (Scenarios 1–2)
**Exit Gate:** Scenarios 1 & 2 playable end-to-end in browser against `Novice`–`Expert` Hegemony AI with passing browser E2E tests, non-blocking Web Worker streaming/watchdog recovery, wire-safe `WireDecisionRequest` reconstruction, role-filtered fog-of-war rendering, save/load parity, and replay scrubber verification.

- **`starcell-engine` Deliverables (`engine/ui/`):**
  - [ ] Interactive zoomable star chart (Galaxy → Province → Star System → Planet → Environ) strictly rendering `ObservedState` + `ObservationEvent` history.
  - [ ] Operative roster, atomic start-of-phase possession/pilot assignment UI, mission planner, transparent odds/modifier tooltips, and combat/search log.
  - [ ] Web Worker `PlayerAgentV2` host receiving JSON `WireDecisionRequest`, reconstructing `LegalActionSpace` locally from `(ObservedState, PublicRules)`, streaming `onBestAction`, cooperative `AbortSignal`, non-looping watchdog fallback, fixed public-segment deadline (`workerCutoff`/`releaseAt` per [UI_UX_SPEC.md](UI_UX_SPEC.md) §3.3), host-private save/load manager, role-filtered replay scrubber, and headless browser E2E suite.

### Phase 4B — Scenario 3 ("Freehold Protocol" Full Galaxy), Visual Pass & Galactic Balance
**Exit Gate:** Full multi-province galactic campaign validates cleanly, passes 100% `assets/SOURCES.md` provenance & SVG sanitization, and clears `N >= 1,300` paired-seed Arena balance & human playtesting across both `relocatable_extension` and `fixed_baseline` HQ presets.

- **`freehold-protocol` Deliverables:**
  - [x] Author **Scenario 3 ("Freehold Protocol")** multi-province galaxy, complete operative/commander/sovereign rosters, full planetary secrets, and `data/scenarios/scn_freehold_protocol.json` and `scn_freehold_protocol_classic.json`.
  - [x] Complete original visual pass (galactic/province maps, portraits, crests, icons, UI tokens), sanitizing all SVGs and recording 100% in `assets/SOURCES.md`.
  - [x] Add `tests/balance/freehold-protocol.json` and `tests/balance/freehold-protocol-classic.json`.
  - [ ] Run `N >= 1,300` paired-seed Arena sweeps + human playtests.

### Phase 5 — `v1.0.0` Release, PvP Transport Verification & Hegemony Campaign Handoff
- **`starcell-engine` Deliverables:**
  - [ ] Freeze `v1.0.0` schemas & `DATA_CONTRACT.md`, updating `engine/loader` supported `schemaVersion` and all synthetic sandboxes (`minimal-sandbox`, `galactic-stress-sandbox`, `hegemony-default-sandbox`) to `"schemaVersion": "1.0.0"` and `"engineVersion": "^1.0.0"`.
  - [ ] Pass `RemoteGameHost` integration test against **`examples/minimal-sandbox/`** (two independent clients + authoritative WebSocket host, keyed cryptographic DRBG, identical `ObservationBatch` parity, zero UI/rules changes).
  - [ ] Pass **`examples/hegemony-default-sandbox/`** (`defaultPlayerRole: "hegemony"`) proving R10 dual-side UI, briefing, and HUD inversion.
- **`freehold-protocol` Deliverables:**
  - [ ] Pass `freehold-protocol` CI `RemoteGameHost` verification invoking the pinned `starcell-engine@v1.0.0` CLI.
  - [ ] Bump `campaign.json` to `"version": "1.0.0"`, `"schemaVersion": "1.0.0"`, and `"engineVersion": "^1.0.0"`, tag `v1.0.0` pinned to `starcell-engine@v1.0.0`, and export clean-room universe bible notes to seed the sibling **Hegemony-focused campaign** repository.

---

## 6. Verification & Release Readiness Matrix (PR Fast Gate vs. Nightly/Release Gate)

### 6.1 PR Fast Gate (Target `<= 3 min` on Every Pull Request)

| Verification Dimension | Automated Engine CLI / Suite | Mandatory Pass Criterion |
|---|---|---|
| **Clean-Room & IP Guard (R1, R2)** | `check-clean-room --mode engine` (`starcell-engine`) & `--mode campaign` (`freehold-protocol`) + repo boundary check | 0 forbidden patterns under each mode's exact repo-relative path-scoped allowlist (§5 Phase 0); 0 JS/TS code in `freehold-protocol`; 0 pack identifiers in engine code/schemas/tests/fixtures |
| **Schema, Negative Tests & SVG Safety (R3)** | `validate-campaign` + `sanitize-svg` + negative schema suite | 0 schema/cross-ref errors; all malformed/traversal/`additionalProperties`/SVG-`<script>`/invalid initial political-control negative tests rejected |
| **Asset Provenance (R9)** | `check-provenance` | 100% bijection between `assets/**` (excluding `SOURCES.md`, `README.md`, `.gitkeep`) and `assets/SOURCES.md`; allowlisted SPDX licenses; unreferenced orphan-asset check deferred to Phase 4 (per `.github/workflows/ci.yml`) |
| **Rules Traceability Matrix (R7)** | `node --test tests/rules/` + inventory coverage check | **100% `REQUIREMENTS_INVENTORY.json` coverage** for active tier(s) + 100% passing golden phase-trace (incl. nested interrupts & no active-role `ordinary_search`), errata/FAQ (all 22 items), orbital detection boundaries, control truth table, positive, negative, boundary, and replay tests |
| **Deterministic Host, Forward Model & Concurrency (R6)** | `node --test tests/core/` | Bit-identical replay hashes; simultaneous commitment tokens pass without stale-revision probes; `project(determinize(obs, p)) === obs` passes; `step()` `<= 30 µs` (T1–2) / `<= 75 µs` (T3) median |
| **Zero-Cheat Noninterference & AI Core (R4, R5, R8)** | `node --test tests/ai/` + import lint | Reference-projector trajectory noninterference passes; 11/11 leak-mutation tests caught (incl. event-body/`causeSeq` leak); ID-renaming invariance passes; batch-partition invariance & `fold(observations, decisionRecords)` parity pass; micro-game thresholds pass (`>= 95%` optimal on Fusion & Scouting; `<= 0.02` exploitability on Matching Pennies for `Veteran`/`Expert`) |
| **Fast Arena Smoke & UI E2E** | `run-arena --smoke` (20 paired games, `Standard`) + Phase 4A browser E2E | 0 raw agent faults; 0 illegal actions/deadlocks; UI/Worker build, `WireDecisionRequest` reconstruction, streaming fallback & E2E pass |

### 6.2 Nightly & Release Certification Gate (Shipped Work Budgets Only)

| Verification Dimension | Automated Harness & Sample Size | Quantitative Pass Criterion |
|---|---|---|
| **Legality, Liveness & Stalemate Fuzz** | `run-arena --fuzz` (`>= 1,000` paired games across Tiers 1–3 & variants) | `0` raw agent faults, `0` illegal actions, `0` exceptions/loops, `0` unrecovered `beliefFault` crashes, stalemate rate `<= 5%`, 100% deterministic replay match |
| **AI Skill Monotonicity (Per-Role Pre-Registered SPRT)** | `run-arena --ladder` across `minimal-sandbox` (T1), `Rim Corridor` (T2), and `galactic-stress-sandbox` / `Freehold Protocol` (T3). Define `p` as expected paired score of higher tier vs. adjacent lower tier on identical seed, role, and fixed opponent tier (`win = 1`, `tie = 0.5`, `loss = 0`), tested via **paired trinomial / Gaussian-approximated SPRT** (`H0: p <= 0.50`, `H1: p >= 0.55`, `α = 0.01 / 24` across all 24 per-scenario role×gap comparisons [2 roles × 4 adjacent gaps × 3 scenarios], `β = 0.20`, hard `maxPairs = 3,500`) | Separate `insurgent` and `hegemony` ratings satisfy `Expert > Veteran > Standard > Novice > RandomLegal` on every scenario; hitting `maxPairs` without crossing the accept boundary is an automatic FAIL (never extend post-hoc) |
| **Belief Calibration, Stress Latency & Anti-Exploit** | `run-arena --calibration --exploits --stress` | Informative HQ trajectories: log-loss `< uniform`, `ECE <= 0.08`, 90% credible set `>= 88%`; uninformative trajectories: within `±0.02` of uniform (gated only where `hqMode !== "disabled"`); scripted exploiters `<= 25%` (`Veteran`) / `<= 15%` (`Expert`); top-M recall `>= 95%`; `Expert` Layer 3 search-prompt latency on `galactic-stress-sandbox` `median <= 200 ms`, `P95 <= 350 ms`, `P99 <= 500 ms` |
| **Scenario Balance Equivalence (Scenarios 1–3)** | `run-arena --balance` (`N >= 1,300` role-swapped pairs/scenario across multiple personalities + exploiter check + human playtest) | TOST equivalence (`90%` power, `alpha = 0.05` two one-sided tests) 90% CI wholly within `[0.45, 0.55]` (or scenario-documented asymmetric band); normalized mission-category Shannon entropy `>= 0.65`; max single-mission share `<= 40%`; median turns inside `scenarioExpectedTurnBands[scenarioId]`; HQ survival/relocation metrics gated only where `hqMode !== "disabled"` |
| **PvP & Dual-Side Campaign Readiness (R6, R10)** | `starcell-engine` `RemoteGameHost` test (`minimal-sandbox`) + `hegemony-default-sandbox` E2E + `freehold-protocol` CI `RemoteGameHost` check | 2-client WebSocket match passes with identical `ObservationBatch` parity & keyed cryptographic DRBG; Hegemony-default campaign flips UI/briefing/HUD cleanly |
