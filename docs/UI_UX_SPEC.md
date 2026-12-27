# UI/UX & Visual Design Specification — Freehold Protocol & Starcell Engine

> **Version 5.0 (UNANIMOUSLY RATIFIED — 3-Model Adversarial Council: 10.0/10 Rules, 9.93/10 Overall; Clean-Room PASS — Opus 10.0/9.9, Codex 10.0/10.0, Gemini Neon 0-finding sign-off)**
>
> **Document Role & Authority:** This specification defines the complete **Tiers 1–3 UI/UX architecture**, end-to-end user flows, interaction contracts, zero-leak fog-of-war and timing defenses, accessibility bar, AI/save/undo/replay UX, dual-side role inversion, and *Freehold Protocol* static SVG visual asset contract. It extends **Starcell Engine**'s Phase 1 UI baseline across two pinned source revisions:
> - **WS-0 (`82d5320`):** `docs/plans/phase-1-star-system-plan.md` §5, `docs/ADR/0003-phase1-star-system-vertical-slice.md`, `engine/core/decisions.ts` (`ALL_DECISION_KINDS`), `engine/core/client.ts`, `engine/core/actions.ts` (`ActionErrorCode`), `engine/core/ids.ts`, `engine/core/presentation.ts`, `engine/core/undo.ts` (`UndoBarrierReason`), `engine/rules/queries/types.ts` (`PreviewKind`), and `scripts/check-boundaries.ts`.
> - **WS-5 (`99332bf`):** `engine/ui/view-model/decision-presentation.ts` (`DECISION_PRESENTATION`, `312` cells across `39 × 8` columns).
>
> **Repository Ownership & Current Baseline Note:** Per Approach #3, **`starcell-engine/engine/ui/` owns all rendering, Preact/Signals UI logic, and Playwright tests**, while **`freehold-protocol` owns only declarative theme tokens (`assets/ui/theme-tokens.json`), sanitized static SVGs (`assets/` + `assets/SOURCES.md`), and original prose.** Currently, `freehold-protocol/starcell-engine.lock.json` is pinned at `1c30961` and migrates to `starcell-engine` Phase 1 `main` in Wave 3. Likewise, `freehold-protocol/.github/workflows/ci.yml` currently runs inline Node validation heredocs; full migration to thin workflows invoking `starcell-engine`'s `sanitize-svg`, `check-provenance`, and `check-clean-room --mode campaign` CLIs is scheduled for Phase 2 (R2/R3 completion).

---

## 1. Non-Negotiable UI/UX Invariants (`UX-1`–`UX-10`) & Contract Bridge

### 1.1 Invariants (`UX-1` through `UX-10`)

*Note: Invariant IDs use the `UX-` prefix so they never collide with Phase 1 UI delivery slices `U1–U5`.*

| # | Invariant | Owning Repo | Automated Gate |
|---|---|---|---|
| **UX-1** | **Pure Client Isolation & Transitive Import Denylist (D2/D3):** `engine/ui/` uses **Vite + Preact + `@preact/signals` + interactive SVG + plain CSS** (Node `>=22.12.0`). Per `starcell-engine/scripts/check-boundaries.ts` (`82d5320`), boundary enforcement operates as a **transitive import denylist**: **`node:*` built-ins are forbidden everywhere in `engine/ui/**`, including `engine/ui/app/main.tsx`**. All `engine/ui/**` modules outside `engine/ui/app/main.tsx` MUST NOT depend (directly or transitively) on authoritative host, `GameState`, host RNG, projection, scheduler, Node-loader, `engine/ai/**`, or internal `engine/rules/**` (under `engine/rules/`, only `engine/rules/queries/**` and `engine/rules/legal/**` are allowed). Alongside `./core/client`, `./rules/legal`, `./rules/queries`, and `./loader/validate`, `engine/ui/**` explicitly imports `engine/core/decisions.js` (`ALL_DECISION_KINDS`, required for `UX-5`). In Phase 3–4, adding `engine/ui/worker/ai-worker.ts` grants a **narrow exemption for `engine/ai/**` imports ONLY** — authoritative host, `GameState`, host RNG, projection, scheduler, and `node:*` targets remain strictly forbidden inside the worker! The optional client-side Player Belief Overlay lives exclusively in `engine/ui/view-model/public-belief-overlay.ts`, consuming strictly `ObservedState` plus viewer `EventLogEntry[]`/`ObservationEvent[]` (zero AI particle/seed imports). | `starcell-engine` | `check-boundaries` CLI + `tsconfig.sim.json` |
| **UX-2** | **Bound-Seat Client Only — Zero Hotseat (D6):** Every human and AI seat interacts exclusively through a single bound `SeatClient<R>` (Phase 1) or `PlayerSession` adapter (Phase 2+) viewing only its own `ObservedState`. Zero shared-screen curtains, `PublicState`, or DOM-purge epochs. Simultaneous `DecisionWindow` barriers (`loss.allocate`) present private prompts against frozen inputs on each seat independently, never mutate peer `promptId` or `expectedView`, and resolve in canonical role order (`insurgent` then `hegemony`). | `starcell-engine` | Type-level isolation + dual-client E2E |
| **UX-3** | **Zero Hidden-Information, Raw-Projection, DOM, ARIA & Timing Leaks (R5/D7):** The observed seat's serialized bound-seat responses, authorized seat-side transport/worker messages, subscription payloads, DOM structure, ARIA trees, CSS classes, tooltips, SVG `<title>`s, focus order, prompt existence, playback dwell pacing, undo availability/reasons, and client-visible storage MUST never vary (after canonicalizing opaque `decisionToken`s per §10) across trajectories sharing identical `RoleSetup[r]` and independently projected permitted views; opponent AI worker traffic is isolated separately and MUST never reach the human client. All **11 normative leak vectors** (§3, §10) are enforced by automated mutation-tested noninterference suites. | `starcell-engine` | Raw-projection + 11-vector reference-projector Playwright suite |
| **UX-4** | **Single Source of Truth for Math (D9):** Zero duplicated rules math in UI components. Every odds bar, shift breakdown, loyalty yield, tax total, upkeep check, and legality badge renders directly from pure `preview*()` / `explain*()` queries injected through `engine/rules/queries/` (18 frozen Phase 1 + 11 proposed Tier 2/M2A + 5 proposed Tier 3 = `34` pure queries). | `starcell-engine` | Shared-formula parity test + snapshot check |
| **UX-5** | **Total Exhaustive `DecisionKind` Coverage:** Every active `DecisionKind` compiles via `satisfies Record<DecisionKind, DecisionPresentation>` against the pinned engine's `ALL_DECISION_KINDS` (`39` kinds in Phase 1 `82d5320`). Proposed Phase 2 extensions (`27` Tier 2 + `18` Tier 3 = `45` proposals; `84` total interactive kinds across Tiers 1–3) are validated **separately** in CI against `REQUIREMENTS_INVENTORY.json` until ratified into the engine union. Non-decision flows (`automatic` host actions and playback beats) are explicitly classified. | `starcell-engine` | Compile-time exhaustiveness + CI inventory check |
| **UX-6** | **Grayscale, Colorblind, Keyboard & Screen-Reader Parity (D10):** Shape silhouette, border geometry, icon glyph, and concise text label carry **100%** of faction, political, PDB, reaction, and alert meaning without color. Every entity type and every `DecisionKind` is inspectable and committable through the keyboard-accessible **List View** table equivalent. | `starcell-engine` | Grayscale screenshot diff + keyboard E2E + ARIA assertions |
| **UX-7** | **Permissive Dependency License Policy — Zero Copyleft (D10):** ADR 0003 D10 (`82d5320`) currently permits **`MIT`, `Apache-2.0`, and `BSD`** dependencies. Because `starcell-engine`'s Phase 1 `package-lock.json` contains `picocolors@1.1.1` (`ISC`), **`ISC` is explicitly flagged as a proposed ADR 0003 D10 amendment pending ratification (or dependency replacement)**. Copyleft packages (`MPL-2.0`, `LGPL`, `GPL`, `AGPL`) are strictly forbidden, **explicitly prohibiting `axe-core`**. Accessibility is enforced via explicit Playwright ARIA, focus, contrast, keyboard, zoom, reflow, `forced-colors`, and grayscale assertions plus a manual screen-reader sign-off at release. | `starcell-engine` | CI license audit |
| **UX-8** | **Zero Executable Code in Campaign Assets (R3/R9):** Campaign packs supply only static sanitized SVGs (allowlisting only exact namespace URLs `http://www.w3.org/2000/svg` and `http://www.w3.org/1999/xlink`), declarative theme token JSON at the single canonical path `assets/ui/theme-tokens.json`, and original prose. Every file under `assets/**` **excluding `assets/SOURCES.md`, `**/README.md`, and `**/.gitkeep`** maps 1:1 into `assets/SOURCES.md`. | `freehold-protocol` (verified by `starcell-engine` CLI) | `sanitize-svg` + `check-provenance` CI |
| **UX-9** | **Non-Blocking AI & Fixed Public-Segment Deadline (R6/R8):** `PlayerAgentV2` runs in a dedicated Web Worker receiving pure JSON `WireDecisionRequest`, streaming `onBestAction` internally, and obeying cooperative `AbortSignal` watchdogs. Every public segment defines two distinct deadlines — `releaseAt = segmentStart + dwellFloorMs` and `workerCutoff = releaseAt - reservedFallbackBudgetMs` (where `dwellFloorMs = schedule(publicSegmentClass, difficulty)` is independent of actual compute time or `playbackSpeed`, and `reservedFallbackBudgetMs` covers the maximum supported deterministic 1-ply fallback chain for that segment). Unfinished worker computation cancels strictly at `workerCutoff`, resolves **all** remaining private prompts in that segment via independently legal deterministic 1-ply fallbacks within `reservedFallbackBudgetMs`, and publishes strictly at `releaseAt` (never introducing a second visible dwell interval). Timeout/crash/fallback diagnostics remain strictly host-private until post-match; visible session failure is restricted strictly to independently established public infrastructure failures. `Normal`, `Fast`, `Instant`, and `Skip` playback yield bit-identical state and event log. | `starcell-engine` | Web Worker E2E + overrun/crash timing test + `Skip === Normal` |
| **UX-10** | **Dual-Side Role Inversion & Campaign-Agnostic Copy (R10):** Every header, map overlay, roster filter, objective tracker, briefing modal, AI status pill (`"<OpponentFactionName> thinking…"`), province count, and hazard badge derives dynamically from campaign data and `VictoryConditionAST`. Symmetrical HUD inversion when `defaultPlayerRole: "hegemony"` is a **future Phase 5 acceptance criterion** verified on `examples/hegemony-default-sandbox/` (absent at `82d5320`). | Both | Phase 5 dual-side Playwright inversion E2E |

### 1.2 Phase 1 (`0.1.0` / `82d5320`–`99332bf`) ↔ Phase 2–5 (`0.2.0` → `1.0.0`) Contract Integration Bridge

| Concern | Phase 1 Frozen Contract (`0.1.0` / `82d5320`) | Phase 2–5 Target Contract (`0.2.0` → `1.0.0`) | Migration / Adapter Strategy |
|---|---|---|---|
| **Client Session** | `SeatClient<R>` (`getView`, `submit`, `getEvents`, `getUndoStatus`, `undo`, `subscribe`) | `PlayerSession` facade wrapping `SeatClient<R>` | Thin adapter maps `ViewUpdate<R>` ↔ `ObservationBatch` |
| **Transitional Projection Gaps** | WS-0 `engine/core/projection.ts` & `projection/types.ts` retain transitional global `revision`, `actionCount`, and live `secretBaseRevealed` and `knownSecretBaseLocationId` | Production WS-2+ bound-seat projector strips global counters prior to serialization; exposes only role-local `viewRevisions[role]` and (for Hegemony under `relocatable_extension`) immutable authorized HQ disclosures | Mandatory WS-2 removal gate verified by `UI-NI-RAW-PROJECTION` before DOM assertions |
| **Optimistic Concurrency** | `ViewVersion<R>` (`{ role, revision: viewRevisions[role] }`), `expectedView`, `promptId` | Role-local `obsSeq` cursor, opaque `decisionToken` capability (authorized strictly on that seat's decision transport, worker request & submission path — never peer/DOM/ARIA/URL/storage/logs/AI/RNG), `ViewVersion<R>` | Role-local monotonicity preserved; peer commits never invalidate `expectedView` or `promptId` |
| **Event & Beat Stream** | `EventLogEntry` (`seq`, `causalParentSeq`), `PresentationBeat[]` | `ObservationEvent` (`seq`, optional `causeSeq`), viewer-local `obsSeq` stream cursor, `ObservationBatch` | Explicit 1:1 adapter; causal parents strictly reference viewer-visible events or public procedure roots |
| **Legality & Validation** | `IntentKernel.legalFor()`, `validateIntent()`, `GameAction` | `LegalActionSpace` (enumerating legal actions without leaking hidden state) | UI consumes injected query/legality facade; never calls host validators directly |
| **AI Interface** | `RandomLegalAgent`, `StarSystemHeuristicAgent` (in-process / worker hook) | `PlayerAgentV2` + `adaptV1Agent` receiving pure JSON `WireDecisionRequest` | Dedicated `engine/ui/worker/ai-worker.ts` (Phase 3–4 narrow `engine/ai/**`-only exemption) |
| **Persistence Envelope** | `SessionStorageClient` (`exportSave`/`importSave: Promise<void>`, `OpaqueSaveBlob { formatVersion: 1, encoded, checksum }`) | Extended host-private save envelope adding `agentSeed`, `AgentSnapshot`, `DecisionRecord[]` | Host-owned persistence only in Solo; client never decodes blobs; hidden/absent in Remote PvP |
| **PRNG Algorithm** | `xoshiro128ss-v1` (host-owned, never exposed to UI/AI) | **256-bit `Xoshiro256**`** (seeded via `SplitMix64`) locally / Arena; keyed **`ChaCha20` / HMAC-DRBG** in `RemoteGameHost` + opaque keyed `AgentRng` *(Phase 2 ADR governance required for host PRNG ratification)* | Strict domain separation; zero UI access to host or AI PRNG state |
| **Political & Controller Vocabulary** | `PlanetControlState` (`hegemony_controlled`, `rebellion`, `insurgent_controlled`, `rebellion_stopped`) + `ActualController` (`"insurgent" \| "hegemony" \| "neither"`) (`ids.ts` L43–49) | Extended campaign vocabulary (`hegemony_state`, `in_rebellion`, `insurgent_state`, `rebellion_stopped`, `destroyed`) + `"uncontrolled"` | Explicit display/schema adapter mapping `hegemony_controlled ↔ hegemony_state`, `rebellion ↔ in_rebellion`, `insurgent_controlled ↔ insurgent_state`, `"neither" ↔ "uncontrolled"` |
| **Variant Flags** | `variantFlags { keepMobileRevealed, rebellionControlIgnoresPdb, actionResolutionMode }`; separately `corrections { detectionDeclineMode, sameCardLoyaltyAndRebellion, officialErrata, officialFaq, scannerVsLevel0Mode, possessionClassification }` and `visibility { undetectedOperativeVisibility, possessionCountsVisible, missionAssignmentsVisible }` (`82d5320:engine/core/config.ts`) | `variantProfile` presets + 19 typed `VAR-OB-01..05` / `VAR-EO-01..14` flags | Adapter maps `keepMobileRevealed → VAR-OB-01`, `rebellionControlIgnoresPdb → VAR-OB-02`, `actionResolutionMode: "dice_table" → VAR-EO-04`; `custom` is a **UI-only selection label** serializing as base `variantProfile` + explicit flag overrides unless the Phase 2 schema is amended |
| **Concede Command** | Not in `SeatClient<R>` at `82d5320` | Proposed host-level `Concede` command returning authoritative `GameOutcome` (`pending ADR`) | Exposed in Top Header menu with second confirmation so post-match reveal stays strictly gated on `outcome !== null` |
| **Victory Contract** | `victorySchedule` / `instantVictory` predicates | Closed `VictoryConditionAST` (`ScoringMetric`, `deadlineScoreThreshold`, `tieBreaker`, `terminalPrecedence`) | Tracker renders purely through `explainVictory` / `explainGalacticVictory` |
| **Theme Token Binding** | `data/factions/factions.json` `theme: { primaryHex, accentHex }` + standalone `assets/ui/theme-tokens.json` | `factions.assetRefs.themeTokens` → `"assets/ui/theme-tokens.json"` validated by `schemas/theme-tokens.schema.json` | Stage 1→Stage 2 non-breaking upgrade at `schemaVersion: 0.2.0` (§7.2); register schema in `IMPLEMENTATION_PLAN.md` §2.3 |
| **Decision Union & Queries** | `ALL_DECISION_KINDS` (`39` kinds, `82d5320`) / `DECISION_PRESENTATION` (`99332bf`) / `18` queries | `+27` T2 (incl. `hq.setupSelect`) + `+18` T3 = `84` kinds; `+11` T2/M2A (incl. shared HQ queries) + `+5` T3 = `34` queries | CI checks active union and `REQUIREMENTS_INVENTORY.json` separately |

---

## 2. End-to-End User Flows, Information Architecture & 4-Level Zoomable Star Chart

### 2.1 Complete Entry-to-Exit Lifecycle Flow

```text
Home [New Game | Continue | Load Save | Settings | Guided First Turn]
  → Scenario Selection (tier badge, turn limit, map preview, estimated length)
  → Role & AI Setup (Human role, AI difficulty [Novice | Standard | Veteran | Expert],
                     optional archetype personality, Solo vs. future Remote PvP)
  → Rules & Variants Drawer (variantProfile preset [standard | optional_balance | extended_overhaul | custom],
                             hqMode selector where scenario permits,
                             19 typed variant toggles [VAR-OB-01..05, VAR-EO-01..14]
                             with live dependency & conflict resolution)
  → Scenario Briefing (campaign-derived prose, starting objective summary from VictoryConditionAST)
  → Interactive Setup (ordered by tier setup sequence; see §2.3)
  → Active Play (Phase Rail, 4-level Star Chart / List View, Preview Cards, Live Playback)
  → Concede (host-level command returning authoritative GameOutcome, with 2nd confirmation)
    OR Natural Authoritative Terminal Outcome
  → Post-Match Summary (deciding VictoryConditionAST clause, key turning points,
                        viewer-safe public-play AI notes ONLY until reveal authorized,
                        post-match-only AI fallback report,
                        separately authorized "Reveal All Hidden State & AI Beliefs" toggle)
  → Replay Scrubber / Rematch / Return Home
```

- **Home & Settings Entries:** `Continue` resumes the latest autosaved Solo match. `Load Save` opens the opaque save picker and requires explicit confirmation before replacing an active match. `Settings` (also accessible in the Top Header) exposes shortcut remapping, live-region verbosity, and reduced-motion override.
- **Host-Level `Concede` Command:** Accessible from the Top Header menu (`proposed host command, pending ADR`); requires a second confirmation and terminates the match authoritatively via the host (setting `outcome !== null` so post-match disclosure rules stay strictly gated on authoritative completion).
- **Variant Conflict Resolution in Setup:** Above the 19 toggles, the **`variantProfile` preset selector** configures `standard`, `optional_balance`, `extended_overhaul`, or `custom` (`custom` is a **UI-only selection label** serializing as the base `variantProfile` plus explicit flag overrides unless `IMPLEMENTATION_PLAN.md` schema is amended to accept it). Toggling a variant with unmet dependencies shows an inline prerequisite prompt (`VAR-OB-03` requires Province domino; `VAR-EO-09` requires `populationHomeworlds`; `VAR-OB-04` requires Strategic Assignments; `VAR-OB-05` requires `hqMode !== "disabled"`). Enabling `VAR-EO-14` disables and labels `VAR-OB-05` as `"Superseded by Graduated Endgame"`. Enabling `VAR-EO-08` disables separate interception-stack options with explicit conflict explanation.
- **AI Settings & Difficulty Policy:** Phase 1 exposes `RandomLegalAgent` and `StarSystemHeuristicAgent`; Phase 3 activates all 4 tiers (`Novice`, `Standard`, `Veteran`, `Expert`) plus role archetypes (`iron_garrison` / `hunter_killer` / `political_technocrat`; `shadow_cell` / `mass_uprising` / `strike_vanguard`). Difficulty is selectable at New Game. Mid-match difficulty changes are **Solo-only**, apply cleanly at the next committed Game Turn boundary, never alter in-flight decisions or dwell schedules mid-segment, and record an audit note in match metadata.

### 2.2 Onboarding — Skippable Guided First Turn
- Available on **Scenario 1 (`scn_first_spark`)** from Home or Briefing (`"Guided First Turn"` toggle; skippable at any step and replayable from `?` Help).
- Runs on a **fixed deterministic tutorial seed** (with static fallback demonstration cards if the player diverges early) so all **5 core beats** always occur reliably: (1) **Move** a transport/operative (evasion vs. PDB), (2) **Detection Check** (`U/D/Dd/E`), (3) **Opposing Search** (why only *detected, unaccompanied* operatives are eligible), (4) **Mission Draw** (ordinary Action Deck vs. bonus draws), and (5) **Bank or Continue** (Start Rebellion unlock).
- **Strict Fog-of-War Rule:** Every hint reads exclusively from **public facts and the player's own private view** — zero hints ever reference hidden opponent units, undeclared items, or deck order.

### 2.3 Responsive Shell, Breakpoints & Five Fixed Regions

| Viewport Width | Support Level | Target Device / Zoom | Layout Shell | Max Fixed Chrome Height | Map / Panel Behavior |
|---|---|---|---|---|---|
| `>= 1600px` | **Full** | Wide Desktop | 3-column (`Left Roster/Jump Rail 264px` + `Center Map` + `Right Inspect/Log 336px`) | `168px` (`48 + 56 + 64`) | Persistent dual rails; full SVG map |
| `1280–1599px` | **Full** | Standard Desktop | 2-column (`Center Map` + `Right Tabbed Panel 336px`) | `168px` | Full SVG map + tabbed `Inspect \| Roster \| Log` |
| `1024–1279px` | **Supported** | Narrow Desktop / Landscape Tablet | Single canvas + collapsible slide-over drawer | `136px` (compact bars) | Map fills viewport; drawer overlays cleanly |
| `640–1023px` | **Supported** | Tablet / **`1280×720` @ 200% zoom (`640×360` CSS px)** | Collapsible compact top bar (`40px`) + single-line phase pill (`32px`) + compact action strip (`40px`) | **`<= 112px`** (`>= 248px` / **`>= 68%`** [exact `68.9%` at `360px`] vertical canvas!) | Full-screen overlay sheets w/ `Review Board`; zero horizontal scroll trapping |
| `320–639px` | **List-View-First** | Phone / Narrow Reflow (WCAG 1.4.10) | Single-column flow, **defaulting to List View** (below `640px`, each table row reflows into a stacked label/value card with zero horizontal overflow) with optional pannable 2D SVG Map toggle (2D spatial map exempt per WCAG 1.4.10) | `<= 96px` sticky header/action | Full-screen sheets; zero clipped controls or horizontal overflow outside 2D map viewport |

- **Viewport Height Rule:** Whenever **`viewportHeight <= 480px`** (e.g., landscape phones such as `844×390`), activate the compact chrome shell (`<= 112px` max height) regardless of width!

**Five Fixed Regions (Desktop `>= 1280px`):**
1. **Top Header (`48px`):** Game Turn (`turnSlot` + tooltip showing match-wide `playerTurnOrdinal`), **Active Turn Role** chip, **Deciding Role** chip (visually distinct so opposing searches and reactions never confuse whose turn it is), AST-driven objective tracker (from `explainVictory` / `explainGalacticVictory` — **zero hardcoded `26 VP` or `Turn 20`**!), Zoom Breadcrumb, **Map / List View toggle**, **`Undo Last Action`** (Solo-only host command, explicitly distinct from bottom-bar `Reset Draft`), `Save` (Solo-only; **hidden in Remote PvP**), `AI Settings`, `Settings`, `Concede` *(menu item w/ 2nd confirmation; proposed host command, pending ADR)*, and `?` (Rules Glossary / Shortcut Help / Replay Tutorial).
2. **Dual-Owner Phase Rail (`56px`):** Separates *whose turn it is* from *who currently decides*.
   - **Tier 1 (`star_system`):**
     - **Setup:** `Hegemony places first → Insurgent places second (a side controlling 0 planets enters from space on Turn 1)`.
     - **Per Game Turn:** `[Insurgent Player Turn: Active Heal (turn.heal) → Movement Start (PDB repair / voluntary reduce / reinforcements) → Prisoner Reassign → Move → Reorganize → Enemy Reaction → Environ Military Combat → Opposing Search (sequential: military & operative) → Active Missions (rearrange [Insurgent atomic possessions + transports] → Camp Sweep [camp.sweep] → assign → ordinary draws → bonus draws → cleanup → natural heal)] → [Hegemony Player Turn: mirror sequence (no Camp Sweep; no possession rearrangement — start of Mission Phase offers only co-located standard-transport reassignment excluding exclusive officer transports) → Replacement Transport (turn.replaceTransport)] → Game Turn Control Checkpoint & Interphase (control conversion precedes instant victory checks & final scoring per RUL-08/RUL-09. Simultaneous instant victories during a Player Turn favor its active owner. During Interphase, after control conversion, Insurgent wins simultaneous instant victories when current VP meets or exceeds the scenario threshold, otherwise Hegemony wins)`.
     *(Four distinct transport/rearrangement windows: (1) Insurgent start-of-Mission-Phase atomic possession & transport rearrangement [`missions.rearrange`; possession transfer is Insurgent-only per `ERR-11`], (2) Hegemony start-of-Mission-Phase co-located standard-transport reassignment excluding exclusive officer transports [`SS-POS-12`, mapped to the Hegemony role variant of `missions.rearrange`], (3) custody/loss-triggered reassignment [`custody.reassignTransport`], and (4) end-of-Hegemony-turn elite officer replacement [`turn.replaceTransport`, `SS-POS-13`]. The Control Checkpoint runs **once per Game Turn**, strictly after both player turns.)*
   - **Tier 2 (`province`):**
     - **Setup:** `Starting FP purchases & deployment → PDBs → Characters & Possessions → Secret HQ Selection (hq.setupSelect, if hqMode !== "disabled")`.
     - **Per Game Turn:** `Reinforce / FP → [Insurgent Player Turn: Interplanetary Move (entry/exit intercept + conditional stationary orbital intercept window when allowStationaryOrbitalInterception === true, strictly BEFORE space combat) → Space Combat → Char Move (start-of-segment static label: "HQ Transit Init" — shown permanently on Insurgent turn whenever hqMode === "relocatable_extension", never conditionally toggled!) → Surface Move → Reaction → Environ Combat → Orbit Reorg → Opposing Search → Missions (rearrange & start-of-phase repair → Camp Sweep → assign → draws → bonus → cleanup → natural heal) → (if hqMode === "relocatable_extension": cooldown decrement)] → [Hegemony Player Turn: mirror (no Camp Sweep; no possession rearrangement; no HQ Transit Init)] → End-of-Turn Checkpoint ([if hqMode === "relocatable_extension": transit completion BEFORE victory] → Unspent-FP Expiry & Cleanup → Victory Evaluation → [if hqMode === "relocatable_extension": cooldown decrement])`.
   - **Tier 3 (`galactic`):**
     - **Setup (5 explicit ordered stages):** `1. Planetary Secrets → 2. Hegemony Private 14-Card Assignment Queue → 3. Insurgent Secret HQ Selection (hq.setupSelect, if hqMode !== "disabled") → 4. Hegemony Military & Character Deploy → 5. Insurgent Deploy`.
     - **4-Player-Turn Galactic Cycle:** `Galactic Events → Resource Admin [Turn 1 tax-exclusion badge] → Strategic Assignment [reveal active card; lift prior-turn disclosure restrictions; reconstruct if exhausted] → PT1 Insurgent (full Province sequence; HQ initiation strictly at start of Insurgent Character Movement if hqMode === "relocatable_extension"; normal secret reveal strictly at opposing-search start; [if hqMode === "relocatable_extension": cooldown decrement]) → PT2 Hegemony (full Province sequence; [if hqMode === "relocatable_extension": transit completion] → Mid-Turn Control & Cleanup → Victory Evaluation → [if hqMode === "relocatable_extension": cooldown decrement]) → PT3 Insurgent (full Province sequence; HQ initiation strictly at start of Insurgent Character Movement if hqMode === "relocatable_extension"; secret reveal at opposing-search start; [if hqMode === "relocatable_extension": cooldown decrement]) → PT4 Hegemony (full Province sequence; [if hqMode === "relocatable_extension": transit completion] → End-of-Turn Control, Galactic Event Expiry & Cleanup → Victory Evaluation → [if hqMode === "relocatable_extension": cooldown decrement])`.
   - **Safe Interrupt Breadcrumbs:** Constructed **exclusively** from viewer-visible `ObservationEvent`s or the public procedure root (never internal frame names, hidden ancestors, or opponent prompt kinds). When the opponent is deciding, the terminal crumb is **ALWAYS** `"Waiting for <OpponentFactionName>…"` with zero sub-step or nesting-depth exposure.
3. **Center Canvas (`SVG Star Chart` or `List View`):** Semantic 4-level zoom (all province counts, names, and hazard modifiers derived dynamically from campaign JSON):
   - **Level 0 — Galaxy View (Tier 3):** Dynamic province territories (`N = campaign.provinces.length`) with borders, tax-schedule slot badges, active Strategic Assignment highlight band (2 linked provinces; dashed border on restricted outside provinces), Provincial Capitals & Central Seat crests, and optional client-side **Player Belief Overlay** (**§3.2**).
   - **Level 1 — Province View (Tier 2–3):** Star-system nodes at canonical `(x, y)` coordinates, jump-lane corridors labeled with `jumpDistance` + dynamic `hazardModifier` badge (`Hazard` icon + `"+<n>"` when `> 0`), drift staging zones (`minor_drift` / `deep_drift`), sovereign emblems, star-faring polity markers, and fleet/transport chips.
   - **Level 2 — Star System View (Tier 1–3):** 1–3 static concentric planet rings (Tier 1) or orbital hub layout (Tiers 2–3) plus explicit **Orbit Box** ring (separating `moving`, `stationary`, `intercepting`, and `transported` unit stacks in Tiers 2–3). Planets split into clickable environ wedges (`5+` environs expand to focused grid cards; max `4` stack chips per wedge before an expandable `+N` overflow badge; per-environ reaction status badge `"available" | "used" | "not eligible"`).
   - **Level 3 — Planet / Environ Focus:** Dedicated dual-lane stack panel (*With Military* vs. *Mission-Ready*), terrain specialization badge (`6` specializations mapped to `EnvironType` / `ActionDeckSection`), `hidingCapacity` *(T2–3, or when supplied)*, `searchModifier` *(T2–3, or when supplied)*, `resourceRating`, `coupRating`, planet-level `coupMarker` (`ObservedPlanet.coupMarker`), `popular_surge` badge, unique creature/populace indicator, PDB gauge (`0..2`, `up`/`down`, next repair parity, scanner suppression ring), 5-dimension political/control track, and secret indicator (`Unrevealed Secret` / role-private peek / `Removed`).
4. **Right Panel (`336px`):** Tabs for **`Inspect`**, **`Roster`** (filterable operatives, commanders, sovereigns, units, possessions, transports, prisoners, healing readiness badges), and **`Log`** (role-filtered viewer-local `ObservationEvent` log with event-type filters, indentation strictly under **visible viewer-local `causeSeq`/`causalParentSeq`** or explicit public procedure roots — never reserving blank indentation for hidden ancestors — and clickable entity links jumping **strictly to event-time `lastKnown` location labeled `"Last seen T<n>"`**).
5. **Bottom Action Bar (`64px`):** Context-sensitive primary commit button (naming highest-cost side effect), explicit local **`Reset Draft`** button (distinct from Header `Undo Last Action`), inline keyboard hints, **Live Playback Controls** (`Pause`, `Step Forward`, `Replay Last Beat`, Speed `Normal | Fast | Instant | Skip`), and indeterminate **AI Status Pill** (`"<OpponentFactionName> thinking…"`).

- **Semantic Zoom & Camera Rules:** Click-to-drill, Breadcrumb click / `Esc` to ascend (§8.2), mousewheel/pinch + accessible `-` / `Reset` / `+` buttons (`50%`–`250%`), `Home` to fit scenario bounds, plus accessible keyboard/button pan controls (§8.3). Zooming **never** drops an in-progress draft.

### 2.4 Canonical Interaction Recipe, Complex Flows, Workload Control & Draft Safety

- **Canonical 5-Step Recipe:** Every interactive action follows **`Select → Target → Configure → Preview → Commit`**.

| Complex Flow | Pointer Steps | Keyboard Steps | Error / Validation Recovery |
|---|---|---|---|
| **Stack Split / Dual-Lane Reorg** (`ops.reorganize`) | Drag or click operative chip → drop/toggle *With Military* ↔ *Mission-Ready* → review contagion & stacking badges → `Commit` | `Tab` to operative → `Enter` to toggle lane → `Space` on `Confirm Stacks` | Exceeding environ cap highlights overflow chip + routes directly to `stack.overflow` |
| **Multi-Hop Hyperjump Plotter** (`space.hyperjump`) | Select fleet → click sequential system nodes (shortest weighted path auto-highlighted) → inspect `nav` vs. `distance + hazard + stack` drift odds → `Commit` | Arrow-key across systems → `Enter` to add waypoint → `Backspace` pops last hop → `Enter` on `Commit` | Restricted outside-assignment jump displays public reason badge + blocks commit via `aria-disabled="true"` unless `emergencyMove` eligible |
| **Orbital Interception & Reserves** (`space.interceptEntryExit` / `space.interceptStationary`) | Click enemy moving/stationary stack → select whole intercepting stack from Orbit Box → read no-reinforcement reserve banner → `Commit` | `Tab` to Orbit Box → `Space` toggles interceptor stack → `Enter` commits | Empty/already-consumed interceptor uses `aria-disabled="true"` + `aria-describedby` reason `"Interceptor already used this turn"` |
| **Mission Group Assembly & Items** (`missions.assign`) | Click Mission-Ready operatives → pick Mission Code → attach optional pre-declared bonus-draw possessions (`"Only you can see this"`) → review `previewMissionSummary` → `Commit` | `Tab` to operative → `Space` checks member → `Tab` to mission radio → `Enter` selects → `Tab` to `Commit` | Unmet prerequisite marks code `aria-disabled="true"` with exact public reason (e.g., Phase 1 Start Rebellion requires capable same-environ Diplomacy/Coup if above Unrest) |
| **14-Card Strategic Assignment Queue** (`galactic.setupArrangeAssignments`) | Drag card row into slot `#1..#14` OR use inline position picker → confirm private preview → `Commit` | `Tab` to card row → activate **`Move up`**, **`Move down`**, or **`Move to position #N`** buttons | Duplicate/missing card prevented; commit stays `aria-disabled="true"` until all 14 slots filled |

- **Tier 3 Workload Control:** At 30+ systems, exposes a **`Needs Attention (N)`** queue pill with `Next` / `Prev` cycling (`N` / `Shift+N`), optional batch confirmation for identical routine choices, and an **End-Phase Guard** dialog when unacted assets remain (`"3 operatives unassigned — End Phase anyway?"`).
- **Draft Revalidation on `ViewUpdate`:** Every open draft revalidates automatically on every `ViewUpdate`. Valid entries persist; invalidated entries stay visible inline tagged with their public reason (never silently erased); **the UI never auto-submits a modified draft**.
- **Irreversible Action Second Confirmation:** Mandatory before committing `galactic.declareAtrocity` (`destroy_planet` / `devastate_environ`), voluntary PDB level reduction, `hq.initiateRelocation` (non-refundable cost), `fixed_baseline` HQ self-disclosure deploy/upgrade, **Concede**, and **Save Overwrite**.

### 2.5 Complete Failure & Empty States

| Condition | User-Visible Copy | Recovery Action |
|---|---|---|
| `STALE_REVISION` | `"This board updated while you were deciding. Your valid choices were kept; review highlighted items."` | Re-sync view, revalidate draft inline, keep focus safe, require explicit re-commit |
| `UNEXPECTED_PROMPT` | `"That prompt expired or changed. The board has been refreshed to the active decision."` | Re-sync `SeatClient.getView()` (e.g., post-undo reissued `promptId`); keep non-conflicting focus |
| `UNEXPECTED_ROLE` | `"This action belongs to the other seat. Your view has been synchronized."` | Reject cleanly without disclosing peer prompt details; re-sync bound-seat view |
| `INVALID_ACTION` | Typed public validation reason (never leaking hidden state) | Highlight offending control; keep remaining draft intact |
| `ENGINE_FAULT` | `"Your last action was not applied; the board is unchanged."` | Offer `Copy Diagnostic ID`, `Export Safe Save` (Solo only), and `Reload Checkpoint` |
| **Recovered Worker Crash / Timeout** | **NO user-visible message.** Keep ordinary indeterminate `"<OpponentFactionName> thinking…"` indicator and identical `releaseAt` deadline. | Cancel unfinished computation at `workerCutoff = releaseAt - reservedFallbackBudgetMs`, silently restart worker for subsequent segments, submit last valid streamed action (or deterministic 1-ply fallback) for the current prompt **and** resolve any remaining private prompts in the same segment via independently legal deterministic 1-ply fallbacks strictly within `reservedFallbackBudgetMs`, and publish at `releaseAt` (never adding a second dwell interval); report fault strictly in post-match summary |
| **Public Infrastructure Failure (unrecoverable)** | `"The opponent can't continue right now."` *(Restricted strictly to independently established public infrastructure failures — never hidden-dependent computation or fallback exhaustion!)* | Offer `Retry` and `Export Save` (Solo only) |
| **Corrupt Save / Incompatible Version** | `"Cannot load save: checksum mismatch or incompatible schemaVersion/rulesFingerprint (expected X, found Y)."` | Reject atomically without overwriting current match; link to `Choose Another Save` |
| **Storage Quota Exceeded** | `"Browser storage is full. Export your save file to keep progress."` | Offer immediate `Download Opaque Save` + `Manage Old Saves` *(during AI segments, client-visible quota/save outcomes are evaluated strictly at the uniform `releaseAt` public-segment checkpoint — never from intermediate private-decision autosaves; §6)* |
| **Zero Legal Actions** | If `Pass` is **explicitly present** in `legalFor()`: `"No active moves — confirm mandatory pass."` Otherwise: **never fabricate an illegal Pass** — await automatic engine advancement or surface recoverable `ENGINE_FAULT`. | Enabled legal `Pass` OR auto-advance / `ENGINE_FAULT` recovery |
| **Empty Roster / Log / Filter** | `"No entries match the active filters."` | Primary `Reset Filters` button |
| **Remote PvP Disconnect / Reconnect** | `"Connection lost — reconnecting (attempt N)… Your seat stays locked."` | Auto-backoff reconnect; re-sync from `viewRevisions[role]`; block submission while offline |

---

## 3. Zero Fog-of-War, Timing, DOM & ARIA Leak Contract (R5 / D6 / D7)

### 3.1 Hidden Data, Transitional Gaps & Positive Disclosure Contract

| Hidden Data Category | UI Rendering Contract (Non-Owning Role) | Explicit Prohibition |
|---|---|---|
| **Undeclared Possessions (`possessionCountsVisible: false` default)** | Zero slot count, card-back, shimmer, tooltip, disabled item button, or ARIA count rendered for opponent. *(If `possessionCountsVisible: true` is configured, renders strictly that public integer.)* **`item.respond`** opens strictly on the **4 Phase 1 public-predicate trigger families** (`Phase 1 plan §5.3, item.respond matrix row`): (1) Insurgent-attacked combat round `> 1`; (2) leaders named with an Insurgent operative on the planet; (3) tagged `creature` / `abort_diplomacy` event affecting an Insurgent group; (4) Hegemony `I` success with an Insurgent operative in the environ. Host **never** conditionally auto-passes based on holdings. Always offers `Pass` + explicit player-controlled, per-trigger, turn-scoped **`"Don't ask again this turn"`** (never inferred). | Never insert hidden DOM nodes (`display: none`, `aria-hidden`), alter prompt timing, or vary button order based on undeclared items. |
| **Phase 1 `D7` Default Operative Visibility** | Explicitly preserves `starcell-engine` D7 default: **undetected operatives (`undetectedOperativeVisibility: "public_untargetable"`) and mission assignments are public** (untargetable by ordinary search until detected), while maintaining projection/compile-time guards ready for future `"hidden_from_opponent"` configs. | Do not hide undetected operatives or mission assignments under Phase 1 default rules. |
| **Concealed Military Stacks (`unitStrengthRevealed: false`) & Positive Disclosures** | Renders strictly from `ObservedConcealedStack` (`{ kind: "concealed_stack", environId, role, count }`) using **one uniform concealed-stack glyph + count** and `"Unrevealed"` label. Sorts strictly by first-observed viewer-local `obsSeq`/`seq` (never manifest index). UI chip keys, selection, and animations bind to the rotating viewer-local handle and drop selection immediately when that handle rotates on lost contact. Preserves immutable `lastKnown` snapshots (`{ observedTurn, observedSeq, observedEnviron, disclosedFacts }`). **Explicit positive disclosures:** (a) **`2 S` Sabotage** reveals the targeted concealed stack (`RUL-19`), reconcealing survivors once reveal grants expire; (b) **concealed-unit elimination** discloses the eliminated unit; (c) **owner-selected `1 T` / `2 T` Subvert Troops & `locals_raid_enemy`** let Non-Phasing (Hegemony) pick via their own `SeatClient<"hegemony">`, revealing only the removed unit without exposing surviving concealed units; (d) **overlapping reveal grants** (e.g., Combat + turn-duration `1 I`) expire independently and reconceal only after the **final** grant expires. **Search rules:** accompanying characters may detach right before a character search; a military-search leader cannot also conduct an independent character search; each successful search group earns an independent combat opportunity (declining clears `encounterFound` while preserving `detectionState === "detected"`). | **Never** display per-unit silhouette classes, strength values in `data-*`/`<title>`/tooltips, or manifest-index sort order. |
| **Planetary Secrets & Decks** | Unrevealed secrets render identically (`"Unrevealed Secret"`). Deck counts display **ONLY** when projected as public by the host (never computed client-side from private peeks, reservations, or hidden draws). Action Deck and Galactic Events hide deck order and unrevealed entries completely. For the Strategic Assignment queue, **the owning Hegemony seat may inspect and arrange its own authorized private queue (consistent with §§2.4 and 8.5)**, while the non-owning Insurgent seat sees only the public active card — **except an authorized, host-issued role-private Galactic Intelligence peek of the next Strategic Assignment card, rendered exclusively to the Insurgent (including in List View and role-filtered replay) with the `"Only you can see this"` badge — never exposing the remaining queue, later reconstructions, or undisclosed card order**. | Never expose deck order, unauthorized top-card previews, or opponent's unrevealed Strategic Assignment queue. |
| **Opponent Prompts & Raw Projection Isolation** | Opponent pending state renders strictly as `"Waiting for <OpponentFactionName>…"`. Zero prompt kind, nesting depth, or sub-step count. **Transitional WS-0 gap:** `82d5320:engine/core/projection.ts` & `projection/types.ts` still carry global `revision`, `actionCount`, and live `secretBaseRevealed` and `knownSecretBaseLocationId`; WS-2 MUST strip global counters before serialization and replace Hegemony's live `secretBaseRevealed` and `knownSecretBaseLocationId` under `relocatable_extension` with immutable authorized disclosures (`UI-NI-RAW-PROJECTION`). **Opaque token scope:** A seat's own opaque `decisionToken` travels **EXCLUSIVELY** on that seat's authorized bound-seat decision transport, worker request (`WireDecisionRequest`), and submission path; it is never sent to the peer seat, rendered in DOM/ARIA/URLs, persisted in viewer storage, logged, or fed into AI reasoning or RNG derivation. | Never expose global `revision`, global `actionCount`, or live hidden HQ booleans or locations in any serialized response, worker message, subscription, DOM, URL, or storage. |
| **Permitted Public Inferences (Explicitly Allowed)** | Visually and textually distinct badge **`"Inferred from Public Play"`** (never mixed into `"Confirmed"` facts): (a) non-disclosing 9th intel gain or repeat planet exclusion; (b) **strictly gated on an enabled, applicable exposed-HQ conjunction predicate whose evaluation window has completed** — prior confirmed HQ + `0` Insurgent-controlled planets + no instant victory firing *(suppressed completely — badge, explanation, and `public-belief-overlay.ts` contribution — whenever `VAR-OB-05` or `VAR-EO-14` disables that predicate!)*; (c) Control-Checkpoint-timed `detected_transport_arrival(destinationPlanetId)` while keeping `hqRevealed === false` for a previously unrevealed HQ. | Never present inferred hypotheses as authoritative facts, and never emit inference (b) when its HQ victory predicate is disabled. |

### 3.2 Three Independent Hidden HQ Mode UX Contracts (`RulesetConfig.hqMode`)

| HQ Mode | Insurgent Seat View | Hegemony Seat View | Critical Anti-Leak & Rule Guarantees |
|---|---|---|---|
| **`disabled`** (Tier 1 default) | Zero HQ controls, lamps, intel counters, or sweep buttons. | Zero HQ controls, lamps, intel counters, or sweep buttons. | Completely omitted from header, Inspect, Phase Rail, Roster, Objective Tracker, and List View. |
| **`fixed_baseline`** (classic Tier 3) | Shows HQ location, live `hqRevealed` state, and **`previewHqDisclosure` warning** before deploying resource-track units at HQ or upgrading HQ PDB (`"Deploy (Reveals Your HQ)"`). Restoring a `down` PDB shows `"Does NOT reveal HQ"`. | Immutable timestamped planet exclusions (2 distinct non-HQ planets sampled **automatically by host** per intel gain; mandatory disclosure on 9th gain after 8 gains / 16 exclusions). Zero relocation or extension-sweep controls. | Ordinary unsuccessful operative searches never eliminate HQ candidates. Host destruction rule: permanent wipe of stored resources, permanent lockout of Resource Track unit purchases (incl. HQ-only elites); local uprising militia preserved. |
| **`relocatable_extension`** (default Tier 2 & 3 Scenarios 2–3) | Shows exact private RP/FP balance, live `hqRevealed` state, relocation button (`4` RP T3 / `2` FP T2, non-refundable). **Initiation window:** strictly at the **start of Insurgent Character Movement** (including Galactic PT1 & PT3); **completion** strictly at the **immediately following Hegemony Control Checkpoint**. **Eligibility:** unoccupied by Hegemony military (not forbidden system, homeworld, or active secret planet; prior sweeps do NOT bar it), reachable by `>= 1` owner-piloted personal transport (`navigation >= 1`). **Cooldown:** match-wide ordinal, set at initiation to `8` T3 / `4` T2 (`4` / `2` on interruption or failed destination recheck), **decremented by `1` at the end of EVERY Player Turn** (including Insurgent turns; on Hegemony turns strictly after victory evaluation). **Transit & Detection:** origin remains searchable/attackable until completion; interrupted by Hegemony entry/combat at origin; **departure detection rolls at initiation**; **arrival detection rolls at completion strictly AFTER destination eligibility recheck passes** *(failed rechecks NEVER roll arrival detection or produce destination confirmation)*; end-of-Hegemony-turn order: `recheck → victory → decrement`. | **Exact Insurgent RP/FP balance is NEVER rendered to Hegemony from Setup onward** (only public accruals & public spending events!). **NO live `hqRevealed` lamp or live objective-tracker checkbox!** Shows strictly immutable timestamped facts: `"HQ confirmed at <environ>, T<n>"`, `"Excluded as of T<n>"` (gain log **never** visibly resets or clears on silent relocation!). **Detection branches (`UI-HQ-DETECTED-RELOC`, `UI-NI-HQ-SILENT-RELOC`):** (i) **Previously unrevealed HQ:** detected departure or arrival emits ONLY generic planet-level `detected_transport_departure(originPlanetId)` / `detected_transport_arrival(destinationPlanetId)` + standard pilot/transport detection, keeping **`hqRevealed === false`** (no exact environ confirmation); (ii) **Previously revealed HQ:** if **either** departure **or** arrival is detected, `hqRevealed` remains `true` at destination and **appends a new immutable `"HQ confirmed at <environ>, T<n>"` fact upon successful completion while preserving earlier facts**; if **both** pass undetected, `hqRevealed` clears silently with zero Hegemony update. Exposes public-legality `HQ Sweep` button **strictly during Hegemony's Opposing Search window** in every HQ-eligible environ with eligible searchers (no detected chars required). | Host evaluates `hqRevealed === true && insurgentControlledPlanetCount === 0` **privately** and publishes only authorized terminal outcome. **Hegemony Galactic Intelligence exclusions are strictly host-`automatic`** (never a Hegemony picker — zero oracle on rejected picks, eligibility set, relocation epoch, reset counter, or retries). **HQ destruction** cancels transit permanently; T3 wipes stored resources & bars Resource Track unit purchases; T2 bars HQ-origin FP deployments while preserving non-HQ FP purchases; both preserve local uprising militia. |

- **Client-Side Player Belief Overlay:** Toggled manually by the player; computed **exclusively** in `engine/ui/view-model/public-belief-overlay.ts` from permitted public viewer observations using deterministic public inputs — zero access to opponent AI particles, posterior history, private seeds, or hidden relocation transitions.

### 3.3 AI Think-Time Masking & Fixed Public-Segment Deadline
- **No Completion-Dependent Extensions or Buckets:** Rounding actual worker compute time to `0.5s/1.0s/1.5s` OR extending past the floor in completion-triggered increments both disclose whether hidden-state computation crossed a threshold. Instead, every opponent segment defines **two distinct predetermined deadlines**:
  `releaseAt = segmentStart + dwellFloorMs` (where `dwellFloorMs = schedule(publicSegmentClass, difficulty)`)
  `workerCutoff = releaseAt - reservedFallbackBudgetMs`
  independent of hidden holdings, search-tree branching, actual worker completion time, **and `playbackSpeed`**. (`playbackSpeed` affects only beat animation *after* `releaseAt`.)
- **Calibration & Closed `publicSegmentClass` Enum:** `publicSegmentClass` is a **closed enum derived strictly from `(tier, publicPhase, activeRole)`** (bounded exclusively by public procedure start/end, never hidden prompt count or branch structure). `reservedFallbackBudgetMs` is sized to cover the **maximum supported deterministic 1-ply fallback chain** for that `publicSegmentClass`, and `dwellFloorMs` is calibrated `>=` measured **P99.9** of **total worker compute per public segment** plus `reservedFallbackBudgetMs` on a named reference device (desktop Chromium, 4-core Web Worker, Scenario 3 stress sandbox).
- **Two-Deadline Cutoff & Multi-Prompt Behavior:** If the worker finishes early, the UI holds output until `releaseAt`. At **`workerCutoff`** (strictly before `releaseAt`!), any unfinished worker computation is cancelled silently (or after a worker crash), the host submits the last valid streamed action (or deterministic 1-ply fallback) for the current prompt, resolves **every remaining private prompt in that segment through its own independently legal deterministic 1-ply fallback strictly within `reservedFallbackBudgetMs`**, and publishes strictly at **`releaseAt` — NEVER introducing another visible dwell interval**. Subsequent public segments use the restarted worker normally. Visible session failure (`"The opponent can't continue right now."`, §2.5) is restricted strictly to **independently established public infrastructure failures** — never hidden-dependent computation or fallback exhaustion!
- **Uniform Floor & Zero Sub-Decision Tells:** Forced passes, `Instant`, and `Skip` playback obey the **exact same `dwellFloorMs`** during AI segments. The AI status pill shows only a pure **indeterminate indicator** (`"<OpponentFactionName> thinking…"` — zero progress meter, zero sub-decision count, zero node counter).
- **Post-Match-Only Fault Reporting:** Mid-match crash, restart, timeout, or fallback notices are **forbidden**. Aborted decisions (`DecisionRecord { aborted: true, planAfter: null }`) and fallback events appear strictly in host-private logs and the **post-match summary**.
- **Production Timing Verification:** Alongside watchdog-disabled deterministic tests, dedicated controlled-latency paired-world tests (`UI-NI-AI-OVERRUN`, `UI-NI-AI-CRASH`) inject fast, slow/overrun, pre-first-stream crash, and timeout worker timings across trajectories containing **0, 1, and multiple private prompts** under identical permitted observations and assert **identical** public release times, announcements, and playback behavior!

---

## 4. Shared 5-Part Preview Card, Tricky-Rule Clarity & 34-Query Catalog

### 4.1 Shared 5-Part Preview Card (`engine/rules/queries/`)
Every tactical and strategic decision renders through one consistent 5-part card consuming `Preview<T>` (`82d5320:engine/core/presentation.ts`):
1. **Outcome Visualization (Strictly Typed to `Preview<T>`):**
   - `exact` **with probability:** probability bar + exact `%` + exact fraction (e.g., `66.7% (4/6)`).
   - `exact` **deterministic (no probability field):** renders the deterministic value/outcome directly — **zero invented `%` bar**.
   - `bounded` → `[lower..upper]` interval range (no misleading single `%`).
   - **`unknown` → NO percentage and NO odds bar** — renders strictly the typed `PublicReason` (`"concealed_enemy_units" | "unrevealed_target_state" | "incomplete_draft" | "not_applicable"`). *(Note: `Preview` `PublicReason` is distinct from free-text legal-builder rejection reasons emitted by `ActionBuilder`.)*
2. **Plain-Language Consequences:** Bulleted state deltas (losses, detection changes, loyalty/control shifts, resource costs, healing cancellations, cooldowns).
3. **Expandable Ordered Working:** Exact formula sequence — e.g.:
   - Combat: `Table 3 → shield −1 = 2 → firefight ×2 = 4`
   - Orbital Detection: `PDB Level 0 down → 5 base met (7 strength = +0 shift) → exceptional downgraded to D`
   - Taxation: `Reduced 50% of 5 = 3 (rounded up) → 0 loyalty shift`
4. **Knowledge Tier & Private-Item Badge:** `Exact` | `Bounded` | `Unknown`. Personal undeclared items included in the viewer's own preview carry **`"Only you can see this"`**.
5. **Named Commit Button:** Explicit verb + highest-cost side effect (`"Commit All-In Search (Reveals 4 Units)"`, `"Launch Determined Assault (2× Losses Both Sides)"`, `"Deploy (Reveals Your HQ)"`).

### 4.2 Tricky-Rule Clarity Guarantees (All 3 Tiers)

- **Tier 1 (`star_system`) Inherited Guarantees (`starcell-engine` §5.2):**
  - *Start Rebellion + Diplomacy/Coup Dependency:* `previewContinueMission` renders all **4 exact conditional messages** from `{ stepsToUnrest, bankedShift, otherUnlockersRemaining, drawsRemainingForRebellion }`:
    1. Reaches Unrest & `drawsRemainingForRebellion > 0`: `"Bank now to unlock Start Rebellion. Continuing keeps it locked for now."`
    2. Reaches Unrest & `drawsRemainingForRebellion === 0`: `"Bank now to reach Unrest (no draws left to complete Start Rebellion this turn)."`
    3. Falls short, no other unlocker: `"Banking now leaves loyalty N step(s) short. Start Rebellion will stay locked."`
    4. Falls short, another unlocker active: `"Still N step(s) short. Coup/Diplomacy could finish the unlock."`
    - *Phase 1 vs. Campaign Plan Scope Note:* Phase 1 engine requires a **capable same-environ** Diplomacy/Coup unlocker (strictly subsequent `R` after banking reaches Unrest by default per `RUL-13`), single final per-environ deck reshuffle, and **mandatory eligible PDB detection unless decline mode (`base.detect`) is enabled**. *(Campaign plan `IMPLEMENTATION_PLAN.md` §3.3 uses broader same-planet wording pending Tier 2–3 reconciliation.)*
    - Assignment displays `"Unlocks when banked Diplomacy/Coup shifts reach Unrest (N needed)"`; wasted `R` logs `"R drawn, not counted: loyalty was <level>"`; Bonus Order defaults unlockers first with reorder warning.
  - *5-Dimension / 12-Row Planet Control Lifecycle Inspector:* Explicitly renders (1) Loyalty track (`Inactive` lock in `in_rebellion` & `insurgent_state`; restored at `Unrest` on `rebellion_stopped` where shifts are permitted), (2) Political State, (3) `"Controlled now by: Hegemony | Insurgent | Uncontrolled"`, (4) Military Occupation (`none` | `hegemony_only` | `insurgent_only` | `both`), (5) PDB Level/Posture + next repair parity + explicit next-transition checklist + rebellion yield from `explainPlanetControl` (**`popular_surge` yield: `2×` on the surged environ, `1×` on other environs, `1×` on `rebellion_stopped` vs. `0` standard**). Covers **all 12 rows of `IMPLEMENTATION_PLAN.md` §3.3**:
    - `hegemony_state` + (`hegemony_only`|`both`|`none`) → `hegemony`; `insurgent_only` + `up` → `hegemony`; `insurgent_only` + `down` → `uncontrolled` (reversible).
    - `in_rebellion` + (`hegemony_only`|`both`) → `uncontrolled`; (`insurgent_only`|`none`) + `down` → `uncontrolled` (Insurgent PDB restoration exception permitted); (`insurgent_only`|`none`) + `up` → `uncontrolled` during turn, converting to `insurgent_state` (`insurgent`) at **end of a Hegemony Player Turn**.
    - `insurgent_state` + (`insurgent_only`|`both`|`none`) → `insurgent`; `hegemony_only` + `up` → `insurgent`; `hegemony_only` + `down` → `uncontrolled` (reversible).
    - `rebellion_stopped` + (`insurgent_only`|`both`|`none`) → `uncontrolled` (loyalty active at `Unrest`, no repeat militia without explicit event exception); `hegemony_only` → **immediate conversion** back to `hegemony_state` (`hegemony`).
    - `destroyed` → permanent `uncontrolled` (`none`, `n/a` PDB, loyalty inactive, `0` territorial VP).
  - *Separate Casualty & Wound Semantics:* Military **`loss.allocate` / `loss.allocateTransit`** enforces whole-unit fulfillment maximizing fulfilled strength **without exceeding** budget (two strength-3 units vs. budget 2 → `"0 units lost — exceeds budget"`). Operative **`opcombat.allocateWounds`** distributes rolled wounds across active combatants **before** capture candidate selection (reduces combat rating floored at `0` before item bonuses; endurance exhaustion eliminates).
  - *Dual-Lane Stacks, Contagion & Healing Readiness:* *With Military* vs. *Mission-Ready* lanes, explicit surface-clear & contagion warnings, `"Heals if idle"` vs. `"Acted: won't heal"` badges with pre-commit cancel warning. Preserves **automatic Tier 1 natural prisoner healing (`ERR-21`)** when undisturbed, distinct from Tier 3 owner-controlled healing decision when questioning is suspended (`"Disturbing blocks healing"`).

- **Tier 2 (`province`) Clarity Guarantees:**
  - *Hyperjump & Drift Plotter:* Shortest weighted path, minimum stack navigation, stack/hazard modifiers, `minor_drift` vs. `deep_drift` probabilities, compulsory recovery turn warnings.
  - *Exact Orbital Detection & Scanner Gauge:* Renders exact thresholds:
    - Operational `up` base: `0` base (`3k` extra strength shifts: **`2 → 3`** marks first shift).
    - `down` or absent PDB: **`5 + 3k`** (`5 / 8 / 11` pips; `7` strength = `+0` shift).
    - Scanner `-1` shift: turns Level 0 `up` into effectively `down` (`5` needed) and turns Level 0 `down` into **doubly suppressed `10 + 3k`** (`10 / 13`; **`12 → 13`** marks first shift).
    - `Level 1–2 up` retains exceptional damage/destruction; `Level 0` downgrades exceptional outcomes to ordinary detection (`D`).
    - Intercepting forces tagged **`"Excluded: Intercepting"`**.
    - Boundary verification set: **`0, 2, 3, 4, 5, 7, 8, 10, 11, 12, 13`**.
  - *Space Combat, Interception Reserves, Carriers & Landing Blockade:* Clearly distinguishes **mandatory intercepted battles** → survivor release → **optional subsequent battle** (mutually exclusive with PDB attack). Shows reserve warning (`"No mid-battle reinforcement allowed — uncommitted ships stay available for later enemy stacks."`), **carrier combat exclusion** (loaded ground units excluded from space combat and destroyed if carrier lost), and **1-for-1 landing blockade selection chosen by the mover**.
  - *Determined Assault Banner:* Attacker-only declaration; per-participant `strength >= 3` check; **`+2 column shift`**; **`2× losses to BOTH sides`**; **`"Excludes PDB target"`**.
  - *3-Family Domino Cascade Preview:* Highlights direction, capital protection, multi-population deduplication, `populationHomeworlds` exceptions, and delayed secondary cascades across (1) single `>= 2`-space Diplomacy/Coup shift, (2) rebellion start/stop, (3) Insurgent-control conversion.

- **Tier 3 (`galactic`) Clarity Guarantees:**
  - *Explicit-Direction Taxation & Central-Seat Lockout:* **`Full`** (`100%` tax, shifts loyalty `1` space toward unrest), **`Reduced`** (`50%` rounded up, `0` shift), **`Waived`** (`0` tax, shifts loyalty `1` space toward Hegemony only where below max). Local capital loss marks province untaxable; **Central Seat loss displays persistent galaxy-wide `0` taxation banner until recaptured**.
  - *Compulsory Upkeep Preflight:* Runs **before** purchases unlock. Displays **Insurgent upkeep exemption**, role-bound caps (**`Hegemony: 99`**, **`Insurgent: 199`**), **capital-loss PDB posture lockout**, **Turn 1 purchase exceptions**, **`urban`/`wild` restriction strictly on `recruitmentCategory`** (independent of deployment terrain), unpaid elite downgrade-to-veteran vs. permanent removal (if veteran pool empty), and unpaid Level 2 PDB drop.
  - *Strategic Assignment Overlay:* Dims non-assigned provinces, highlights legal destinations (capital / homeworld / Central Seat) plus local & emergency move exceptions, and notes `"Restrictions lift at next Game Turn's Strategic Assignment Stage"` after HQ disclosure.
  - *HQ Relocation & HQ Sweep Panel (Shared Milestone 2A Queries):*
    - **Insurgent Relocation (`relocatable_extension`):** Private cost (`4` RP / `2` FP, non-refundable), match-wide ordinal `cooldownRemainingPlayerTurns` (`8`/`4` normal, `4`/`2` interrupted/failed, decremented after **every** Player Turn), end-of-Hegemony-turn order (`recheck → victory → decrement`), permanent HQ destruction outcomes (Tier 2 vs. Tier 3 per §3.2).
    - **Hegemony `HQ Sweep`:** Uses Search Table math — **never labeled as AI value-of-information**. Displays **`"Chance to find the HQ if it is here: X% (m/n)"`** factoring `environ.hidingCapacity + hqConcealmentModifier` (default `+2`) and `environ.searchModifier`, searcher auto-detection / all-in reveal & search-group consumption warning, and failure text **`"Not found. This does not rule the site out."`**
  - *AST-Driven Victory Tracker:* Rendered **exclusively** from the scenario's `VictoryConditionAST` via `explainVictory` / `explainGalacticVictory` (zero hardcoded `26 VP` / `Turn 20`; hides HQ UI when `hqMode === "disabled"`; suppresses disabled instant predicates across **all** surfaces!). **Tier 1 Simultaneous Victory Precedence (`RUL-08` / `RUL-09`):** (a) Interphase control conversion precedes instant victory checks and final scoring; (b) simultaneous instant victories during a Player Turn favor the **active Player Turn's owner**; (c) simultaneous instant victories during Interphase compare Insurgent VP against the scenario threshold (`explainVictory` fixtures verify all three!). For Tier 3 baseline: evaluates `>= 26 VP` at **both** Hegemony-turn checkpoints (reversible highest-single-class VP: Central Seat & First-Province Capital both `5`, other capital `4`, homeworld `3`, standard `1`); applies configured `deadlineScoreThreshold` strictly **before** tie-break logic (`UI-RULE-DEADLINE`); reflects immediate neutralization and configurable `terminalPrecedence` (`instant_all_operatives_neutralized > instant_exposed_hq_zero_planets > insurgent_territorial_threshold > turn_deadline_hegemony`). **Critical `relocatable_extension` Hegemony Rule:** For the **Hegemony instant victory / Insurgent instant defeat** HQ conjunction, the Hegemony tracker **NEVER** shows a met/unmet status, live checkbox, or derived progress indicator — strictly static explanatory rule text plus `"Last confirmed T<n>"` or `"Never confirmed"`! Permitted Public Inference (b) is suppressed completely (badge, explanation, and `public-belief-overlay.ts` contribution) whenever `VAR-OB-05` or `VAR-EO-14` disables that predicate (`UI-RULE-DEADLINE`). `explainGalacticVictory` returns identical values across paired silent-relocation worlds (`UI-NI-HQ-SILENT-RELOC`). Tier 1–2 preserves capped `±1 VP` Gather Intelligence and independent tie-breakers.

### 4.3 Complete 34-Query Catalog (`engine/rules/queries/`, Zero Forward Tier Dependency)
- **Tier 1 — 18 Frozen Queries (`82d5320:engine/rules/queries/types.ts`):** `previewDetectionOdds`, `previewDefenseFire`, `previewSearchOdds`, `previewExposure`, `previewMilitaryCombat`, `previewOperativeCombatRound`, `previewBreakOff`, `previewMissionSummary`, `previewContinueMission`, `previewLossAllocation`, `explainPlanetControl`, `previewRebellion`, `previewReorganization`, `previewControlChange`, `previewItemUse`, `explainMissionEligibility`, `explainHealing`, `explainVictory`.
- **Tier 2 / Milestone 2A — 11 Proposed Pure Queries *(incl. shared HQ queries required by Milestone 2A `relocatable_extension`!)*:** `previewHyperjump`, `previewOrbitalInterception`, `previewSpaceCombat`, `previewRakingFire`, `previewOrbitalLanding`, `previewDeterminedAssault`, `previewDominoCascade`, `previewRepairCheck`, **`previewHqRelocation`**, **`previewHqDisclosure`**, **`previewHqSweep`**.
- **Tier 3 — 5 Proposed Pure Queries (pending Phase 2 ratification):** `previewTaxation`, `explainUpkeepObligations`, `explainStrategicAssignment`, `previewAtrocityBacklash`, `explainGalacticVictory`.

---

## 5. Exhaustive 3-Tier `DecisionKind → DecisionPresentation` Matrix, Traceability & Playback Beats

### 5.1 Live Playback Beats, Controls & Input Lock (WCAG 2.2.2)
- `subscribe` delivers `ViewUpdate<R>` with `PresentationBeat[]` referencing strictly viewer-local visible `causalParentSeq` or public procedure root.
- **Live Controls:** **`Pause`**, **`Step Forward`**, **`Replay Last Beat`** (resuming strictly from paused beat index), and speed selector **`Normal | Fast | Instant | Skip`**:
  - `Instant`: `0ms` inter-beat animation delay, plays beat-by-beat, **honors `dwellFloorMs`**.
  - `Skip`: jumps to latest committed view, **honors `dwellFloorMs`**.
  - **`Skip === Normal`** produces bit-identical final state and event log.
- **Playback Input Lock (`UI-RULE-PLAYBACK-LOCK`):** Submissions and commits are strictly **disabled** while paused, stepping, replaying historical beats, or viewing any cursor behind the latest committed view. Pending human interrupts **drain earlier playback beats** before unlocking input.
- **Toast & Alert Discipline:** Non-blocking toasts auto-dismiss after **`6s`**, **pause on pointer hover or keyboard focus**, remain recorded permanently in `Log`, and never cover active commit buttons. Mandatory alerts use `role="alert"` and stay pinned until acknowledged. `prefers-reduced-motion: reduce` swaps slides/pulses for crisp instant opacity/border changes.

### 5.2 Frozen Phase 1 Tier 1 Matrix — All 39 Baseline `DecisionKind`s

*`ALL_DECISION_KINDS` (`39/39`) attributed to WS-0 **`82d5320`**; `DECISION_PRESENTATION` fields (`312/312` cells across 8 columns) attributed to WS-5 **`99332bf`**. Phase 2 adds tier-conditional `previewDominoCascade` to `missions.bankOrContinue` / `missions.chooseTarget` (and `rebellion.purchase` / control conversions) and extends `turn.heal` to cover owner-controlled prisoner healing in Tier 3 when questioning is suspended. The Hegemony variant of `missions.rearrange` shows transports only, hides possession controls, and uses the display label `"Keep Transports"`.*

| `DecisionKind` | Surface | Inline Items | Previews | `passLabel` | `consequenceKeys` | `fixtureId` | Slice |
|---|:-:|:-:|---|---|---|---|:---:|
| `setup.placeForces` | `map` | `false` | `explainPlanetControl` | `null` | `deployment_stacking`, `starting_control` | `fixture_setup_placeForces` | `U1` |
| `setup.assignPossessions` | `slideover` | `false` | `explainPlanetControl` | `null` | `possession_ownership`, `transport_capacity` | `fixture_setup_assignPossessions` | `U1` |
| `turn.heal` | `slideover` | `true` | `explainHealing`, `previewItemUse` | `"Skip Active Healing"` | `stack_wound_clear`, `item_breakdown_risk` | `fixture_turn_heal` | `U2` |
| `ops.begin_movement` | `map` | `false` | `previewControlChange` | `"Confirm Movement Start"` | `pdb_repair_parity`, `reinforcement_placement`, `voluntary_pdb_reduction` | `fixture_ops_begin_movement` | `U2` |
| `ops.prisoners` | `inspect` | `false` | `explainMissionEligibility` | `"Keep Current Guards"` | `prisoner_custody`, `guard_mission_lock` | `fixture_ops_prisoners` | `U2` |
| `ops.move` | `map` | `true` | `previewDetectionOdds`, `previewDefenseFire`, `previewExposure`, `previewItemUse` | `"End Movement"` | `detection_check`, `defense_fire`, `contagion_exposure`, `acted_healing_cancel` | `fixture_ops_move` | `U2` |
| `ops.reorganize` | `map` | `false` | `previewReorganization` | `"Confirm Stacks"` | `dual_lane_split`, `stacking_limit`, `mission_stack_contagion` | `fixture_ops_reorganize` | `U2` |
| `stack.overflow` | `slideover` | `false` | `previewLossAllocation` | `null` | `mandatory_overflow_elimination` | `fixture_stack_overflow` | `U2` |
| `loss.allocateTransit` | `slideover` | `false` | `previewLossAllocation` | `null` | `transit_military_loss`, `escort_destruction_rule` | `fixture_loss_allocateTransit` | `U2` |
| `loss.allocate` | `slideover` | `false` | `previewLossAllocation` | `null` | `simultaneous_loss_allocation`, `squad_interrupt_risk` | `fixture_loss_allocate` | `U3` |
| `reaction.move` | `map` | `true` | `previewDetectionOdds`, `previewExposure`, `previewItemUse` | `"Pass Reaction"` | `reaction_consumed`, `intra_planet_detection`, `surface_foot_clear` | `fixture_reaction_move` | `U2` |
| `base.detect` | `bar` | `false` | `previewDetectionOdds` | `"Decline Detection"` | `detection_roll`, `decline_departure_clear` | `fixture_base_detect` | `U2` |
| `base.fire` | `bar` | `false` | `previewDefenseFire` | `"Hold Fire"` | `two_way_base_fire`, `base_damage_risk` | `fixture_base_fire` | `U2` |
| `combat.order` | `map` | `false` | `previewMilitaryCombat` | `null` | `combat_resolution_sequence` | `fixture_combat_order` | `U3` |
| `combat.declare` | `slideover` | `true` | `previewMilitaryCombat`, `previewItemUse` | `"Decline Attack"` | `attacker_declaration`, `all_units_participate` | `fixture_combat_declare` | `U3` |
| `combat.nameLeader` | `slideover` | `true` | `previewMilitaryCombat`, `previewItemUse` | `"No Leader"` | `leader_column_shift`, `mission_stack_transfer` | `fixture_combat_nameLeader` | `U3` |
| `search.declare` | `slideover` | `true` | `previewSearchOdds`, `previewItemUse` | `"Skip Search"` | `sequential_search_order`, `searcher_becomes_detected`, `military_reveal` | `fixture_search_declare` | `U3` |
| `search.respond` | `slideover` | `true` | `previewSearchOdds`, `previewItemUse` | `"Commit Hiding Response"` | `hiding_item_disclosure`, `personal_item_visibility` | `fixture_search_respond` | `U3` |
| `opcombat.engage` | `slideover` | `true` | `previewOperativeCombatRound`, `previewItemUse` | `"Forfeit Engagement"` | `locked_weapon_mode`, `capture_column_shift` | `fixture_opcombat_engage` | `U3` |
| `opcombat.posture` | `slideover` | `true` | `previewOperativeCombatRound`, `previewBreakOff`, `previewItemUse` | `null` | `active_inactive_lanes`, `break_off_penalty`, `ordered_shield_math` | `fixture_opcombat_posture` | `U3` |
| `opcombat.allocateWounds` | `slideover` | `true` | `previewLossAllocation`, `previewItemUse` | `null` | `wound_elimination`, `capture_candidate_order` | `fixture_opcombat_allocateWounds` | `U3` |
| `opcombat.resolveDisabled` | `slideover` | `false` | `previewOperativeCombatRound` | `null` | `disabled_sole_combatant_outcome` | `fixture_opcombat_resolveDisabled` | `U3` |
| `item.respond` | `slideover` | `true` | `previewItemUse` | `"Pass Item Window"` | `public_predicate_window`, `explicit_suppress_toggle` | `fixture_item_respond` | `U3` |
| `custody.assignGuard` | `slideover` | `false` | `explainMissionEligibility` | `null` | `guard_assignment`, `release_if_unguarded` | `fixture_custody_assignGuard` | `U3` |
| `custody.reassignTransport` | `slideover` | `false` | `explainMissionEligibility` | `null` | `transport_ownership_transfer`, `deck_return_if_unclaimed` | `fixture_custody_reassignTransport` | `U3` |
| `missions.rearrange` | `slideover` | `true` | `previewMissionSummary`, `explainMissionEligibility`, `previewItemUse` | `"Keep Possessions"` | `only_rearrange_window`, `transport_reassignment` | `fixture_missions_rearrange` | `U4` |
| `missions.assign` | `slideover` | `true` | `previewMissionSummary`, `explainMissionEligibility`, `previewItemUse` | `"Skip Mission Assignment"` | `mission_group_formation`, `rebellion_unlock_prerequisite`, `bonus_draw_preview` | `fixture_missions_assign` | `U4` |
| `reward.assign` | `slideover` | `true` | `previewMissionSummary`, `explainMissionEligibility`, `previewItemUse` | `null` | `scavenged_possession_assignment` | `fixture_reward_assign` | `U4` |
| `camp.sweep` | `slideover` | `false` | `previewControlChange` | `"Skip Camp Sweep"` | `military_reveal_sweep`, `camp_removal_threshold` | `fixture_camp_sweep` | `U4` |
| `event.chooseForce` | `slideover` | `false` | `previewOperativeCombatRound` | `null` | `auto_found_force_selection` | `fixture_event_chooseForce` | `U4` |
| `event.chooseOption` | `slideover` | `false` | `previewControlChange` | `null` | `action_event_branch_outcome` | `fixture_event_chooseOption` | `U4` |
| `missions.chooseEnviron` | `map` | `false` | `previewMissionSummary` | `null` | `environ_mission_order` | `fixture_missions_chooseEnviron` | `U4` |
| `missions.drawOrStop` | `slideover` | `false` | `previewContinueMission`, `previewMissionSummary` | `"Stop Drawing (Forfeit Bonus Draws)"` | `action_card_draw`, `early_stop_forfeits_c3` | `fixture_missions_drawOrStop` | `U4` |
| `missions.bankOrContinue` | `slideover` | `false` | `previewContinueMission`, `previewMissionSummary` | `"Continue Drawing (Push Your Luck)"` | `bank_loyalty_unlock`, `defer_abort_risk` | `fixture_missions_bankOrContinue` | `U4` |
| `missions.bonusOrder` | `slideover` | `false` | `previewContinueMission`, `previewMissionSummary` | `null` | `bonus_draw_order`, `unlocker_before_rebellion_warning` | `fixture_missions_bonusOrder` | `U4` |
| `missions.chooseTarget` | `slideover` | `false` | `previewMissionSummary` | `null` | `mission_target_selection` | `fixture_missions_chooseTarget` | `U4` |
| `rebellion.purchase` | `map` | `false` | `previewRebellion` | `null` | `rebellion_fp_spawn`, `withhold_overflow_units` | `fixture_rebellion_purchase` | `U4` |
| `rebellion.attack` | `map` | `false` | `previewRebellion`, `previewMilitaryCombat` | `"Skip Rebellion Combat"` | `immediate_rebellion_combat`, `no_leader_column_bonus` | `fixture_rebellion_attack` | `U4` |
| `turn.replaceTransport` | `bar` | `false` | `previewDetectionOdds` | `"Decline Replacement"` | `elite_officer_transport_replacement` | `fixture_turn_replaceTransport` | `U5` |

### 5.3 Proposed Phase 2 Tier 2 / Milestone 2A Matrix (27 Proposed Kinds — Pending Phase 2 Ratification)

*None of these 27 names belongs to the pinned `82d5320` union yet; CI validates them against `REQUIREMENTS_INVENTORY.json` upon Phase 2 kickoff.*

| Proposed `DecisionKind` | Surface | Inline Items | Previews | `passLabel` | `fixtureId` |
|---|:-:|:-:|---|---|---|
| `province.purchaseUnits` | `slideover` | `false` | `previewControlChange`, `explainPlanetControl` | `"Skip Purchases"` | `fixture_province_purchaseUnits` |
| `province.upgradePdb` | `map` | `false` | `previewControlChange`, `previewHqDisclosure` | `"Skip Upgrade"` | `fixture_province_upgradePdb` |
| `province.deployReinforcements` | `map` | `false` | `previewControlChange`, `previewHqDisclosure` | `null` | `fixture_province_deployReinforcements` |
| `space.move` | `map` | `true` | `previewHyperjump`, `previewDetectionOdds`, `previewItemUse` | `"End Space Move"` | `fixture_space_move` |
| `space.hyperjump` | `map` | `true` | `previewHyperjump`, `previewItemUse` | `"Cancel Jump"` | `fixture_space_hyperjump` |
| `space.recoverDrift` | `map` | `false` | `previewHyperjump` | `null` | `fixture_space_recoverDrift` |
| `space.interceptEntryExit` | `map` | `false` | `previewOrbitalInterception`, `previewSpaceCombat` | `"Decline Interception"` | `fixture_space_interceptEntryExit` |
| `space.interceptStationary` | `bar` | `false` | `previewOrbitalInterception`, `previewSpaceCombat` | `"Decline Stationary Intercept"` | `fixture_space_interceptStationary` |
| `space.declareBattle` | `slideover` | `true` | `previewSpaceCombat`, `previewItemUse` | `"Decline Subsequent Battle"` | `fixture_space_declareBattle` |
| `space.nameLeader` | `slideover` | `true` | `previewSpaceCombat`, `previewItemUse` | `"No Space Leader"` | `fixture_space_nameLeader` |
| `space.combatPosture` | `slideover` | `true` | `previewSpaceCombat`, `previewBreakOff`, `previewItemUse` | `null` | `fixture_space_combatPosture` |
| `space.allocateLosses` | `slideover` | `false` | `previewLossAllocation` | `null` | `fixture_space_allocateLosses` |
| `space.fleetDetachAttack` | `slideover` | `true` | `previewSpaceCombat`, `previewDetectionOdds`, `previewItemUse` | `"Skip Detachment Attack"` | `fixture_space_fleetDetachAttack` |
| `space.rakeFire` | `bar` | `false` | `previewRakingFire` *(one-sided, NOT `previewDefenseFire`!)* | `"Hold Rake Fire"` | `fixture_space_rakeFire` |
| `space.reorganizeOrbit` | `map` | `false` | `previewReorganization` | `"Confirm Orbit"` | `fixture_space_reorganizeOrbit` |
| `space.loadTransport` | `inspect` | `false` | `previewHyperjump`, `explainMissionEligibility` | `"Skip Loading"` | `fixture_space_loadTransport` |
| `space.unloadTransport` | `inspect` | `false` | `previewOrbitalLanding` | `"Skip Unloading"` | `fixture_space_unloadTransport` |
| `space.transferCharacters` | `slideover` | `false` | `explainMissionEligibility` | `"Keep Current Stack"` | `fixture_space_transferCharacters` |
| `landing.surfaceMove` | `map` | `true` | `previewOrbitalLanding`, `previewDetectionOdds`, `previewItemUse` | `"End Landing"` | `fixture_landing_surfaceMove` |
| `landing.blockadeSelect` | `slideover` | `false` | `previewOrbitalLanding` | `null` | `fixture_landing_blockadeSelect` |
| `landing.determinedAssault` | `slideover` | `true` | `previewDeterminedAssault`, `previewMilitaryCombat`, `previewItemUse` | `"Standard Assault"` | `fixture_landing_determinedAssault` |
| `province.repairPossession` | `slideover` | `true` | `previewRepairCheck`, `previewItemUse` | `"Skip Repair"` | `fixture_province_repairPossession` |
| `province.summonSovereign` | `slideover` | `true` | `previewMissionSummary`, `explainMissionEligibility` *(NO `previewDominoCascade`!)* | `null` | `fixture_province_summonSovereign` |
| `province.orbitalRescue` | `slideover` | `true` | `previewMissionSummary`, `previewDetectionOdds`, `previewOperativeCombatRound` | `"Skip Orbital Rescue"` | `fixture_province_orbitalRescue` |
| `hq.setupSelect` | `map` | `false` | `explainPlanetControl` *(shared T2 & T3 secret HQ init!)* | `null` | `fixture_hq_setupSelect` |
| `hq.initiateRelocation` | `map` | `false` | `previewHqRelocation` | `"Stay at Current HQ"` | `fixture_hq_initiateRelocation` |
| `hq.sweep` | `slideover` | `false` | `previewHqSweep`, `previewDetectionOdds` | `"Skip HQ Sweep"` | `fixture_hq_sweep` |

### 5.4 Proposed Phase 2 Tier 3 Matrix (18 Proposed Kinds — Pending Phase 2 Ratification) & Non-Decision Flows

| Proposed `DecisionKind` | Surface | Inline Items | Previews | `passLabel` | `fixtureId` |
|---|:-:|:-:|---|---|---|
| `galactic.setupPlaceSecrets` | `map` | `false` | `explainGalacticVictory` | `null` | `fixture_galactic_setupPlaceSecrets` |
| `galactic.setupArrangeAssignments` | `slideover` | `false` | `explainStrategicAssignment` | `null` | `fixture_galactic_setupArrangeAssignments` |
| `galactic.setupDeploy` | `map` | `false` | `explainGalacticVictory`, `explainStrategicAssignment` | `null` | `fixture_galactic_setupDeploy` |
| `galactic.declareTaxation` | `slideover` | `false` | `previewTaxation`, `explainPlanetControl` | `null` | `fixture_galactic_declareTaxation` |
| `galactic.payUpkeep` | `slideover` | `false` | `explainUpkeepObligations` | `null` | `fixture_galactic_payUpkeep` |
| `galactic.purchaseUnits` | `slideover` | `false` | `explainUpkeepObligations`, `previewControlChange`, `previewHqDisclosure` | `"Skip Purchases"` | `fixture_galactic_purchaseUnits` |
| `galactic.adjustPdbPosture` | `map` | `false` | `previewControlChange`, `previewHqDisclosure` | `"Keep Postures"` | `fixture_galactic_adjustPdbPosture` |
| `galactic.revealAssignment` | `bar` | `false` | `explainStrategicAssignment` | `null` | `fixture_galactic_revealAssignment` |
| `galactic.reconstructAssignments` | `slideover` | `false` | `explainStrategicAssignment` | `null` | `fixture_galactic_reconstructAssignments` |
| `galactic.emergencyMove` | `map` | `true` | `previewHyperjump`, `previewItemUse` | `"Decline Emergency Move"` | `fixture_galactic_emergencyMove` |
| `galactic.revealSecret` | `slideover` | `false` | `previewMissionSummary` | `null` | `fixture_galactic_revealSecret` |
| `galactic.archiveRemoveTrap` | `slideover` | `false` | `previewMissionSummary`, `previewItemUse` | `null` *(mandatory total removal per Errata #22)* | `fixture_galactic_archiveRemoveTrap` |
| `galactic.declareAtrocity` | `slideover` | `false` | `previewAtrocityBacklash`, `explainGalacticVictory` | `"Decline Atrocity"` | `fixture_galactic_declareAtrocity` |
| `galactic.questionPrisoner` | `slideover` | `true` | `previewMissionSummary`, `previewItemUse` | `"Suspend Questioning"` | `fixture_galactic_questionPrisoner` |
| `galactic.chooseIntelReward` | `slideover` | `false` | `previewMissionSummary`, `explainGalacticVictory` | `null` | `fixture_galactic_chooseIntelReward` |
| `galactic.orbitalStrike` | `slideover` | `true` | `previewMissionSummary`, `previewDefenseFire`, `previewItemUse` | `null` | `fixture_galactic_orbitalStrike` |
| `galactic.resourceTheft` | `slideover` | `true` | `previewMissionSummary`, `previewItemUse` | `null` | `fixture_galactic_resourceTheft` |
| `galactic.specialQuest` | `slideover` | `true` | `previewMissionSummary`, `explainGalacticVictory`, `previewItemUse` | `null` | `fixture_galactic_specialQuest` |

- **Two Explicit Non-Decision Flows:**
  1. **Galactic Event Disclosure** is a **non-blocking `PresentationBeat`** (never a blocking `DecisionKind`).
  2. **Hegemony Galactic Intelligence HQ Candidate Exclusions** are strictly **host `automatic`** (2 distinct non-HQ candidate planets sampled privately without Hegemony input; never an interactive chooser).

### 5.5 Interactive Rule-to-Decision Traceability Matrix

| Rule / Requirement | `DecisionKind` or `automatic` | Deciding Role | Timing | Legal Context & Key Semantics | Preview(s) | Fixture ID |
|---|---|---|---|---|---|---|
| **Prisoner healing vs. questioning** | `automatic` (T1 `ERR-21`), `turn.heal` (T3 owner-heal ext.), `galactic.questionPrisoner` | Automatic (T1) / Prisoner owner (T3 heal) / Captor (question) | Owning Mission Phase / T3 Mission | T1 natural healing automatic if undisturbed. T3 questioning requires same-environ/prisoner stack + `intelligence`, excludes guards/prisoners from other missions, disturbs prisoner (blocking healing), yields Hegemony HQ intel gain; suspended questioning exposes owner-controlled healing decision | `explainHealing`, `previewMissionSummary` | `fixture_prisoner_heal_question` |
| **Sovereign assassination** | `missions.assign` + `missions.chooseTarget` | Acting role | Mission Phase | Pre-activation target selection, eligibility & visibility checks; capture removes sovereign | `explainMissionEligibility`, `previewOperativeCombatRound` | `fixture_sovereign_assassination` |
| **Camp removal** | `camp.sweep` + `automatic` political removal | Hegemony (sweep) / `automatic` | **Start of Insurgent Mission Phase, after `missions.rearrange`** / Loyalty shift | Revealed Hegemony strength `>= environ.size + 3`; **separate automatic removal when loyalty becomes `dissent` or `unrest`, or the planet enters rebellion** (does not require controller change!) (`UI-RULE-CAMP-WINDOW`) | `previewControlChange` | `fixture_camp_sweep` |
| **Orbital prisoner rescue** | `province.orbitalRescue` | Insurgent | Mission Phase | `bonus_only` draws; max 1 rescue per planet/orbit per Mission Phase; 1 transport + pilot `navigation` contribution; failure triggers detection/combat/retreat | `previewMissionSummary`, `previewDetectionOdds`, `previewOperativeCombatRound` | `fixture_province_orbitalRescue` |
| **Possession rearrangement & transport replacement** | `missions.rearrange` (Insurgent atomic / Hegemony transport-only), `custody.reassignTransport`, `turn.replaceTransport` | Insurgent / Hegemony | Start of Mission Phase / Custody loss / End of Hegemony Turn | Explicitly distinguishes 4 windows: **(1)** Insurgent start-of-Mission-Phase atomic possession & transport rearrangement (`ERR-11`); **(2)** Hegemony start-of-Mission-Phase co-located standard transport reassignment excluding exclusive officer transports (`SS-POS-12`, Hegemony role variant of `missions.rearrange`); **(3)** custody/loss-triggered reassignment (`custody.reassignTransport`); and **(4)** end-of-Hegemony-turn elite officer replacement (`turn.replaceTransport`, `SS-POS-13`, scenario cap, controlled planet) | `previewMissionSummary`, `explainMissionEligibility`, `previewDetectionOdds` | `fixture_missions_rearrange`, `fixture_missions_rearrange_hegemony_transport`, `fixture_custody_reassignTransport`, `fixture_turn_replaceTransport` |
| **Space combat & landings** | `space.interceptEntryExit`, `space.interceptStationary`, `space.declareBattle`, `space.combatPosture`, `space.allocateLosses`, `space.rakeFire`, `landing.blockadeSelect` | Defender (intercept) / Active (battle) / Mover (blockade) / Both (losses) | Interplanetary Move, Space Combat & Landing | Mandatory intercepted battles → survivor release → optional subsequent battle (mutually exclusive with PDB attack); carrier combat exclusion & loss; 1-for-1 landing blockade chosen by mover; withdrawal | `previewOrbitalInterception`, `previewSpaceCombat`, `previewRakingFire`, `previewOrbitalLanding`, `previewLossAllocation` | `fixture_space_battle_chain` |
| **Galactic Intelligence** | `automatic` (Hegemony) / `galactic.chooseIntelReward` (Insurgent) | Host (Hegemony) / Insurgent (reward) | Mission Completion | Hegemony: 2 automatic exclusions toward 9th-gain disclosure (no oracle!). Insurgent: choose 1 secret inspect, next assignment peek, or hidden Hegemony stack reveal *(role specifics pending Phase 2 ratification)* | `previewMissionSummary`, `explainGalacticVictory` | `fixture_galactic_intel_split` |
| **Special Quests** | `galactic.specialQuest` | Insurgent | Mission Phase | Explicit choice, target, and quest progression tracking *(pending Phase 2 ratification)* | `previewMissionSummary`, `explainGalacticVictory` | `fixture_galactic_specialQuest` |
| **Atrocities** | `galactic.declareAtrocity` | Hegemony | Event-triggered opportunity during **either side's** missions | Max 1 per opportunity; location & revealed-HQ eligibility restrictions; capability-tagged units (`devastate_environ` vs. `destroy_planet`); irreversible destruction w/ 2nd confirm | `previewAtrocityBacklash`, `explainGalacticVictory` | `fixture_galactic_declareAtrocity` |
| **Assignment reconstruction** | `galactic.reconstructAssignments` | Hegemony | Strategic Assignment Stage | Handles 14-card queue exhaustion and legal reconstruction order | `explainStrategicAssignment` | `fixture_galactic_reconstructAssignments` |
| **Variant decisions** | See **Appendix A** (`19` rows) | Per variant | Per variant | Maps added choices & superseded/replaced prompts (`VAR-EO-04` replaces bonus draws; `VAR-EO-08` replaces separate interceptions) | Per variant | `VAR-OB-01..05`, `VAR-EO-01..14` |

---

## 6. Opponent AI, Save/Load, Undo & Role-Filtered Replay UX

1. **Non-Blocking Web Worker AI & Fixed Public Deadline:**
   - Dedicated `engine/ui/worker/ai-worker.ts` (Phase 3–4 narrow `engine/ai/**`-only exemption in `check-boundaries.ts`) executes `PlayerAgentV2` over pure JSON `WireDecisionRequest`, streaming `onBestAction` silently internally.
   - Strict fixed public-segment deadline `dwellFloorMs = schedule(publicSegmentClass, difficulty)` (§3.3), pure indeterminate spinner (`"<OpponentFactionName> thinking…"`), zero sub-decision meters, zero mid-match fallback/crash/restart messages.
   - At `workerCutoff = releaseAt - reservedFallbackBudgetMs` (strictly before `releaseAt`), unfinished computation cancels silently and emits host-private `DecisionRecord { aborted: true, planAfter: null }`; the host submits the last valid streamed action (or deterministic 1-ply fallback) for the current prompt, resolves any remaining private prompts in the same public segment via independently legal 1-ply fallbacks strictly within `reservedFallbackBudgetMs`, publishes at `releaseAt` (no second dwell interval), restarts silently for subsequent segments, and surfaces diagnostics **strictly in the post-match summary**.
2. **Save / Load Authority, Interrupt Safety & Trust Boundary:**
   - **Solo only:** Uses host-owned `SessionStorageClient` (`exportSave(): Promise<OpaqueSaveBlob>` / `importSave(blob: OpaqueSaveBlob): Promise<void>`). **Autosaves at every committed human decision boundary and at a uniform public-segment checkpoint at `releaseAt` for AI segments** (any intermediate private-decision persistence writes and their failures remain strictly host-private and never surface client-visible notices or alter client-visible persistence state); allows immediate manual `Save` at **any human prompt (including nested interrupts, per Engine Gate G)**; prompts crash recovery on reload; requires second confirm to overwrite a manual slot. Manual saves clicked during AI thinking queue/execute cleanly against the uniform public-segment boundary. **For every manual save or autosave during an AI segment**, `"Saved"` toasts, slot metadata and timestamps, and client-visible storage quota/fault notices depend **solely** on the uniform public-segment checkpoint and are held until `releaseAt` (`dwellFloorMs`) completes; the displayed timestamp is the public release time, and intermediate autosave counts are never shown.
   - **Opaque Archive Isolation & Uniform Public-Size Quota Reservation:** Host-private archive bytes (which necessarily differ between hidden worlds) stay strictly behind `SessionStorageClient` using a uniform public-size slot reservation / fixed-size padding strategy (so differing private archive lengths cannot cross a browser storage quota threshold asymmetrically at the `releaseAt` checkpoint) — the client **never decodes** save blobs, and storage noninterference tests scope equality checks to client-visible storage, slot metadata, and recovery presentation (`UI-NI-SAVE-BOUNDARY`).
   - **Remote PvP:** Save export, save import, host logs, agent snapshots, and opponent-view capabilities are **completely absent/hidden**.
   - **Honest Trust Boundary:** Local save encoding + checksum provides **spoiler resistance and corruption detection, not cryptographic security**. Incompatible `schemaVersion` / `rulesFingerprint` saves are refused atomically with actionable mismatch details.
3. **Separated `Reset Draft` vs. `Undo Last Action` (`engine/core/undo.ts`):**
   - Bottom-bar **`Reset Draft`** discards only unsent local UI selections (always safe).
   - Header **`Undo Last Action`** calls `SeatClient.undo(expectedView)` strictly in Solo mode, driven by `SeatClient.getUndoStatus()`. Availability, disable timing, and `blockedReason` tooltips are **identical across observationally equivalent worlds**.

   | `UndoBarrierReason` (`82d5320:engine/core/undo.ts`) | Exact Disabled Tooltip Copy |
   |---|---|
   | `no_reversible_checkpoint` | `"No reversible action earlier in this turn."` |
   | `rng_consumed` | `"Undo unavailable: random outcome already rolled."` |
   | `card_accessed` | `"Undo unavailable: deck card already accessed."` |
   | `opponent_disclosure` | `"Undo unavailable: information already disclosed to your opponent."` |
   | `opponent_or_ai_acted` | `"Undo unavailable: opponent turn or reaction already resolved."` |
   | `simultaneous_commitment` | `"Undo unavailable: simultaneous choice already committed."` |
   | `terminal_outcome` | `"Undo unavailable: match has already ended."` |
   | `irreversible_effect` | `"Undo unavailable: irreversible rule effect already applied."` |
   | `remote_session` | `"Undo is only available in Solo matches."` |

4. **Role-Filtered Replay Scrubber & Separately Authorized Post-Match Reveal:**
   - Steps monotonically across viewer-local `obsSeq`/`seq` (never exposing global revision). **Only the host** consumes `DecisionRecord[]` prior to authorized disclosure, replaying recorded decisions **without ever rerunning AI**.
   - **Pre-Game-End:** The rendered board at cursor `n` equals the **viewer's pure fold of `events[0..n]`** (never authoritative state!).
   - **Post-Match Disclosure:** The `"Reveal All Hidden State & AI Beliefs"` toggle unlocks **ONLY** after authoritative terminal confirmation (`outcome !== null`) **AND** receipt of a separately authorized post-match disclosure payload. Reaching the final cursor of a local replay never unlocks hidden state, and hidden history is **never** preloaded into active client DOM, memory, or browser storage.

---

## 7. Dual-Side Symmetry, Palette Reconciliation & Theme Token Contract (R10)

### 7.1 Complete 13-to-22 (21 Active + 1 Retired) `LORE_BIBLE.md` Palette Reconciliation Table

*All WCAG 2.1 contrast ratios below are programmatically verified against `#18212A` (Panel), `#0B0F14` (Map Canvas), `#10161B` (Shell), `#1B2430` (Briefing Card), and `#2E3A46` (Slate Iron Fill).*

| Token Name | Hex | Source | Role / Usage | Exact WCAG 2.1 Ratios | WCAG Tier | Grayscale Shape / Border Rule |
|---|---|---|---|---|---|---|
| **Star Chart Obsidian** | `#0B0F14` | `LORE_BIBLE` | Map canvas backdrop; dark badge text | Base canvas (`17.04:1` w/ `#EDF2F5`) | Canvas | Base layer |
| **Shell Midnight** | `#10161B` | Survey-Plate | Outer app shell | Base shell (`16.15:1` w/ `#EDF2F5`) | Shell | Base layer |
| **Panel Slate** | `#18212A` | Survey-Plate | Elevated card/panel surface | Base panel (`14.44:1` w/ `#EDF2F5`) | Surface | Elevated `1px` crisp border |
| **Deep Slate** | `#1B2430` | `LORE_BIBLE` | Briefing card / stealth surface fill | `1.23:1` vs `#0B0F14` / `1.16:1` vs `#10161B` | **Fill-Only** | Requires `1px` `#B8C2CC` or `#F0A43A` border (never border alone) |
| **Slate Iron** | `#2E3A46` | `LORE_BIBLE` | Counter / garrison surface fill | `1.40:1` vs `#18212A` / `1.66:1` vs `#0B0F14` (`9.14:1` w/ `#E8E4DA`) | **Fill-Only** | Requires high-contrast stroke (`>= 3:1`) around counter |
| **Survey White** | `#EDF2F5` | Survey-Plate | Primary body text & light badge text | `14.44:1` panel / `17.04:1` map / `10.29:1` `#2E3A46` | **Body (`>= 7:1`)** | Primary typography |
| **Ash Off-White** | `#E8E4DA` | `LORE_BIBLE` | Insurgent counter typography | `12.82:1` panel / `12.33:1` `#1B2430` / `9.14:1` `#2E3A46` | **Body (`>= 7:1`)** | Counter typography |
| **Cold Silver** | `#B8C2CC` | `LORE_BIBLE` | Secondary text, fleet labels, PDB ratings | `9.01:1` panel / `10.64:1` map / `8.67:1` `#1B2430` | **Body (`>= 7:1`)** | Secondary labels |
| **Freehold Amber Stroke** | `#F0A43A` | Survey-Plate | `insurgent` chip stroke/text on dark | `7.81:1` panel / `9.22:1` map | **Body (`>= 7:1`)** | **Notched bevel octagon chip** (`crest_freehold_compact`) |
| **Signal Gold** | `#F2B94B` | `LORE_BIBLE` | `insurgent` highlight & outer focus halo | `9.16:1` panel / `10.81:1` map | **Body (`>= 7:1`)** | Two-tone focus ring outer halo (§8.3) |
| **Freehold Amber Fill** | `#D9822B` | `LORE_BIBLE` | `insurgent` solid badge fill | **`6.57:1` w/ `#0B0F14` text** (`5.57:1` panel) | **Control/Badge (`>= 4.5:1`)** | Solid notched banner; dark text only |
| **Directorate Sky Stroke** | `#74B4FF` | Survey-Plate *(dark-surface pair)* | `hegemony` chip stroke/text on dark | `7.53:1` panel / `8.89:1` map | **Body (`>= 7:1`)** | **Double-rule square chip** (`crest_sovereign_directorate`) |
| **Directorate Crimson** | `#9E2A2B` | `LORE_BIBLE` | `hegemony` solid crest/badge fill | **`6.60:1` w/ `#EDF2F5` text** (`2.19:1` panel / `2.58:1` map) | **Fill-Only + Border** | Mandatory `>= 1.5px` `#EDF2F5` or `#74B4FF` outer border; never unbordered stroke/text! |
| **Authority Brass** | `#C29B57` | `LORE_BIBLE` | Provincial capitals / Central Seat | `6.30:1` panel / `7.43:1` map | **Control/Badge (`>= 4.5:1`)** | Crown/star-ring node halo |
| **Jump-Lane Cyan** | `#3FA7D6` | `LORE_BIBLE` | Standard hyperjump corridors | `7.06:1` map / `5.98:1` panel | **Control/Badge (`>= 4.5:1`)** | Solid `1.5px` line + distance pip |
| **Hazard Violet Fill** | `#7A4E9D` | `LORE_BIBLE` | Drift/hazard solid badge fill | **`5.47:1` w/ `#EDF2F5` text** (`2.64:1` panel / `3.12:1` map) | **Fill-Only + Border** | Mandatory `>= 1.5px` `#B78FE0` border; never unbordered on panel! |
| **Hazard Lavender Stroke** | `#B78FE0` | Survey-Plate | Drift/hazard lane stroke & text | `6.22:1` panel / `7.34:1` map | **Control/Badge (`>= 4.5:1`)** | Dashed double-line + chevron glyph |
| **Unrest Amber** | `#E09F3E` | `LORE_BIBLE` | Political Unrest threshold | `7.13:1` panel / `8.42:1` map | **Body (`>= 7:1`)** | Half-filled circle + `"UNREST"` |
| **Rebellion Scarlet (Retired)** | `#D64045` | `LORE_BIBLE` *(superseded)* | *Retired for dark-surface text/stroke* | `3.63:1` panel / `4.28:1` w/ `#0B0F14` | **FAILS AA** | Superseded by `#F16A6F` below |
| **Rebellion Coral** | `#F16A6F` | Survey-Plate *(replaces `#D64045`)* | Active rebellion text & icon | `5.45:1` panel / `6.44:1` map | **Control/Badge (`>= 4.5:1`)** | Triangle warning glyph + `"REBELLION"` |
| **System Alert Magenta** | `#FF6FA8` | Survey-Plate | Mandatory-action alert | `6.27:1` panel / `7.41:1` map | **Control/Badge (`>= 4.5:1`)** | Diamond exclamation glyph + text |
| **Ready Emerald** | `#4CC38A` | Survey-Plate | Success / safe / healing ready | `7.35:1` panel / `8.68:1` map | **Body (`>= 7:1`)** | Checkmark circle + `"READY"` |

- **Strict Contrast & Hue-Disambiguation Rules:** `#9E2A2B`, `#7A4E9D`, `#2E3A46`, `#1B2430`, and `#D64045` are **NEVER** used as unbordered dark-surface text or thin strokes. Similar hues are separated by distinct geometry + text: `#74B4FF` Hegemony double-rule square vs. `#3FA7D6` `1.5px` jump lane; `#9E2A2B` double-rule crest vs. `#F16A6F` triangle warning + `"REBELLION"`; and **`#E09F3E` Unrest half-filled circle + `"UNREST"` vs. `#F0A43A` Insurgent notched bevel octagon chip**. Sub-`7:1` semantic colors are strictly restricted to control/badge/stroke slots (`>= 4.5:1`), never body prose.
- **Doc Sync Note:** When this spec merges, `docs/LORE_BIBLE.md` §1.2 (palette notes) & §4.2 (aligning loyalty scale `-3/+3` → `-2/+2` to match `ids.ts` & `factions.json`), `docs/HEGEMONY_CAMPAIGN_SEED.md`, and **`docs/IMPLEMENTATION_PLAN.md` (L381 & L542 think-time bucketing → fixed public-segment deadline)** will be updated, and Phase 1 `data/factions/factions.json` `theme` will use dark-surface-safe pairs (`insurgent: #F0A43A / #F2B94B`, `hegemony: #74B4FF / #C29B57`).

### 7.2 Canonical Theme Token Contract (`assets/ui/theme-tokens.json`)
- **Single Canonical Path:** **`assets/ui/theme-tokens.json`** (no alternate token filenames).
- **Two-Stage Binding:**
  - *Stage 1 (`schemaVersion: 0.1.0`, Wave 2D):* Committed at `assets/ui/theme-tokens.json` (logged in `assets/SOURCES.md`) while `data/factions/factions.json` retains `{ primaryHex, accentHex }`.
  - *Stage 2 (`schemaVersion: 0.2.0+`, Phase 2–4):* `factions.assetRefs.themeTokens` references `"assets/ui/theme-tokens.json"`, validated by `schemas/theme-tokens.schema.json` (registered in `IMPLEMENTATION_PLAN.md` §2.3 upon Phase 2 kickoff).
- **Anti-Injection & Contrast Guardrails:** Loader accepts **only** allowlisted `--sc-*` custom-property keys with strict `^#[0-9A-Fa-f]{6}$` hex values (zero CSS strings, `url()`, or expressions). Every resolved fg/bg pair is contrast-checked automatically at load time; any failing override logs a warning and falls back to Survey-Plate engine defaults.

### 7.3 Dual-Side Role Inversion (`defaultPlayerRole: "hegemony"`)
- **Future Phase 5 Acceptance Criterion** (not yet built at `82d5320`): Verified on `examples/hegemony-default-sandbox/` — swaps default briefing framing, pins the Directorate crest/tokens to the primary header/roster slot, flips objective tracker to AST-driven Hegemony victory predicates (`All Operatives Neutralized` / static HQ conjunction rule + last-confirmed timestamp / **scenario deadline hold per `VictoryConditionAST`**), and derives status copy (`"<FactionName> thinking…"`) purely from campaign JSON with zero campaign-ID branching.

---

## 8. Accessibility, Focus Management, Keyboard Ergonomics, List View Parity & Motion (D10)

### 8.1 Non-Modal Decision Regions & Focus Management Contract

| Transition / Overlay | Role & Containment | Initial Focus | Return Target | Removed-Entity Fallback |
|---|---|---|---|---|
| **Decision Slide-Over** | **Non-modal labelled region (`role="region"`)** — NO focus trap so players can freely consult Map, Log, Roster & Help! Includes **`Review Board`** / **`Return to Decision`** toggle preserving draft & focus. | Region heading (`tabindex="-1"`) or first enabled control | Invoking trigger button or selected map node | Active Phase Rail segment heading |
| **True Modal (Confirmations, Help, Settings) & Narrow-Viewport Full-Screen Sheet** | `role="dialog" aria-modal="true"` with strict focus trap; narrow sheets also expose **`Review Board`** | Dialog heading or first enabled control | Invoking control | Top Header landmark |
| **Nested Interrupt** | Non-modal region (or sheet on narrow viewport) — **UNLESS user is focused inside `<input>`/`<textarea>`** (shows pinned `role="alert"` banner with `"Switch to Interrupt"` button!) | Region heading | Underlying suspended prompt / draft control | Parent public procedure root |
| **Semantic Zoom / List↔Map Toggle** | No trap; canvas/table remain freely navigable | Zoom breadcrumb or mirrored entity node/row | Mirror control in opposite view | Planet/system hub or first row |

- **Landmark Cycling (`F6` / `Shift+F6`):** Cycles cleanly through **`Header → Phase Rail → Canvas / List View → Right Panel → Active Decision → Action Bar`**.

### 8.2 Strict `Esc` Precedence
1. Close open tooltip or popover.
2. Close **dismissible** overlay/drawer (Inspect, Help, Settings) — **preserving any in-progress draft** — or collapse non-modal Decision Region via `Review Board`.
3. Zoom out one semantic level (`Level 3 → 2 → 1 → 0`).
- **Canceling a draft requires clicking the explicit `Reset Draft` button.** Mandatory decision prompts cannot be cancelled or dismissed with `Esc`.

### 8.3 Keyboard Model, Accessible Disabled Controls, Two-Tone Focus Rings & Panning
- **Composite Canvas & Spatial Traversal:** Interactive SVG canvas uses `role="application"` with concise `aria-describedby` keyboard-navigation instructions (preventing screen-reader browse-mode interception of arrows). Roving `tabindex` + spatial-neighbor arrow traversal covers provinces, star systems, jump lanes, orbit stacks, planet wedges, and roster rows. Auto-pans focused SVG nodes into view; explicit **`Pan ↑ / ↓ / ← / →`** buttons and `Shift+Arrow` keys support keyboard panning. Ordered queues (14-card assignments, Bonus Order) expose explicit **`Move up`**, **`Move down`**, and **`Move to position #N`** buttons. Every interactive SVG node carries explicit `role="button"` / `role="group"`, concise `aria-label`, and `aria-describedby` status links.
- **Focusable Disabled Controls with Reasons:** Actions blocked by rules or prerequisites use **`aria-disabled="true"`** (remaining keyboard-focusable, ignoring activation!) paired with `aria-describedby` pointing to their public reason — never native HTML `disabled` when an explanation must be read!
- **Two-Tone Focus Ring:** Because `#F2B94B` vs. `#F0A43A` is `1.17:1` and vs. `#D9822B` is `1.65:1`, **every** focusable HTML and SVG element renders a **two-tone ring (`2px` `#0B0F14` inner spacer + `2px` `#F2B94B` outer halo = `10.81:1` internal contrast)** using dual SVG strokes inside `<svg>` (never relying on CSS `outline-offset` alone).
- **Single-Key Shortcuts (remappable, individually disableable, ignored in inputs):** `M` Move, `S` Search, `I` Inspect, `R` Roster, `L` Log, `V` Map/List toggle, `U` Undo Last Action, `N`/`Shift+N` Next/Prev Needs Attention, `Z` Reset Zoom, `P` Pause/Resume Playback, `?` Help/Glossary.

### 8.4 Touch / Pointer Hit Targets
- Minimum **`32×32` CSS px in screen space** at every zoom level (`50%`–`250%`), enforced via inverse-zoom invisible SVG hit padding. Whenever a pointer event falls inside **two or more padded `32×32` hit areas**, clicking opens an accessible **Target Disambiguation Popover** listing all overlapping entities by public name.

### 8.5 Complete List View Field-by-Field Parity Table

*Below `640px`, each table row reflows into a stacked label/value card with zero horizontal overflow.*

| Domain Layer | Required Table Columns / Accessible Fields | Direct Decision Completion |
|---|---|---|
| **Provinces (T3)** | Name, tax slot, tax rate, active Assignment flag, capital/Central Seat status, aggregate intel notes | Tax declaration, assignment reveal/reconstruct |
| **Star Systems (T2–3)** | Name, province, coordinates, sovereign emblem, polity markers, drift staging zone | Hyperjump target, drift recovery, emergency move |
| **Jump Lanes & Hazards** | Origin ↔ Destination, `jumpDistance`, `hazardModifier`, drift zone link | Route waypoint selection |
| **Orbit Stacks (T2–3)** | System/planet, stack status (`moving`/`stationary`/`intercepting`/`transported`), visible/concealed chips | Interception, load/unload, transfer, rake/battle |
| **Planets (T1–3)** | Loyalty (+ `Inactive` lock), political state, actual controller, occupation, PDB (`0..2`, `up`/`down`, repair parity), **coup marker (`ObservedPlanet.coupMarker`)**, **`popular_surge` status**, VP class | Control choices, PDB repair/reduce/upgrade, taxation, rebellion |
| **Environs (T1–3)** | Terrain/category, `size`, **`resourceRating`**, `hidingCapacity` *(T2–3, or when supplied)*, `searchModifier` *(T2–3, or when supplied)*, **`coupRating`**, reaction status (`available`/`used`/`not eligible`), creature/populace, secret status, dual-lane stacks | Move, search, combat, mission assign, HQ sweep, atrocity |
| **Characters (T1–3)** | Location, lane (*With Military* / *Mission-Ready*), wounds, detected status, acted/healing readiness, guard/prisoner link, own possessions, assigned transport | Active heal, move, opcombat, custody, prisoner heal/question |
| **Military Units (T1–3)** | **Revealed units** display viewer-authorized strength, status, and capability tags. **Concealed stacks** (`ObservedConcealedStack`) display **ONLY** public location, role, count, and a uniform `"Unrevealed"` label; **suppress all concealed-unit capability tags, status metadata, per-unit rows, filters, sorting keys, accessible descriptions, and tooltips**. | Move, attack, loss allocation, subversion |
| **Possessions & Transports (T1–3)** | Viewer-permitted items & ships only (owner, kind, durability, concealment, passenger count, damaged state) | Rearrange, item response, repair, transport replace |
| **Missions & Camps (T1–3)** | Mission code, members, accumulated letters, aborted flag, unlocker link, Insurgent Camp presence & sweep threshold | Assign, draw/stop, bank/continue, bonus order, camp sweep |
| **Strategic Assignment Queue (T3)** | Owner-only (`#1..#14` ordered list with `Move up`/`down`/`to #N`); opponent sees public active card only, **except an authorized, host-issued role-private Galactic Intelligence peek of the next Strategic Assignment card, shown only to the Insurgent with `"Only you can see this"` (never exposing the remaining queue or undisclosed order)** | Setup queue arrangement, reconstruction |
| **HQ Pins & Pings** | Immutable `"HQ confirmed"` (T`<n>`), `"Excluded as of T<n>"`, planet-level departure/arrival pings, `"Inferred"` badges | HQ setup/relocation (Insurgent), HQ sweep (Hegemony) |
| **Current Decision Panel** | Dedicated inline slot hosting any active `DecisionKind` lacking a natural entity row (e.g., `event.chooseOption`, `galactic.specialQuest`) | Completes every decision directly inside List View |

- **Hard Parity Requirement:** Every single `DecisionKind` across Tiers 1–3 MUST be completable end-to-end inside **List View** without touching the SVG map.

### 8.6 Screen-Reader Live-Region Coalescing
- Polite ARIA announcements queue and **coalesce bursts into one concise summary per public segment** during `Fast` / `Instant` / `Skip` playback (zero announcement flooding).
- Verbosity setting: **`Detailed` | `Standard` (default) | `Essential`**.
- `role="alert"` is reserved strictly for mandatory required user actions, faults, or interrupt notices (never routine roll commentary).

### 8.7 `forced-colors: active` & `prefers-reduced-motion: reduce`
- **`forced-colors: active`:** Explicit SVG styling binds surfaces to `Canvas`, linework/text to `CanvasText`, active/selected rings to `Highlight`, disabled items to `GrayText`, and preserves `<pattern>` hatch/dash fills so silhouettes remain distinguishable without author colors.
- **`prefers-reduced-motion: reduce`:** Replaces all zoom tweens, slides, and pulse animations with instant crisp opacity/border swaps.

---

## 9. *Freehold Protocol* Visual Asset, Provenance & Map Geometry Contract (`assets/**`)

### 9.1 Pattern-Based CI Baseline (`R3`), Future Structural Sanitizer & Provenance (`R9`)
- **Current `ci.yml` Pattern-Based Validation (verbatim):** Rejects `<script\b`, `\bon[a-z]+\s*=`, `javascript:`, `<foreignObject\b`, `\bdata:[^\s"'<>)]+`, and every `http://`/`https://` URL except exact `http://www.w3.org/2000/svg` and `http://www.w3.org/1999/xlink`.
- **Phase 2 Structural Sanitizer (`starcell-engine` `sanitize-svg` CLI & loader boundary):** Upgrades from regex checks to structural XML/CSS parsing, rejecting bare `data:` as well as `<image`, `<font`, `@font-face`, `vbscript:`, `<animate`, `<set`, `<!DOCTYPE`, `<!ENTITY`, external CSS `url(`/`@import` (including inside inline `style` attributes), unanchored `xmlns` text outside XML attributes, and missing/malformed `viewBox`. **Same-document fragment references (`url(#pattern-id)`) remain explicitly LEGAL** so SVG `<pattern>` hatch/stripe fills work! Icons and portraits MUST declare `preserveAspectRatio="xMidYMid meet"` with **no hardcoded `width`/`height` attributes**.
- **Provenance Bijection (`R9`):** Every file under `assets/**` **excluding `assets/SOURCES.md`, `**/README.md`, and `**/.gitkeep`** — explicitly **including `assets/ui/theme-tokens.json`** — MUST map 1:1 to a row in `assets/SOURCES.md` recording `File Path`, `Author / Tool`, `License` (`Original (MIT)`, `MIT`, `CC0-1.0`, or `CC-BY-4.0`), and `Provenance / Notes` (including full attribution for any `CC-BY-4.0` asset). The initial placeholder row MUST be removed when the first asset is committed. Phase 2 adds an **orphan-asset reference check** once `assetRefs` is live in `0.2.0`.

### 9.2 Staged Asset Manifest (Defining **Wave 2D**)

*Wave 2D is the Phase 1 Tier 1 original SVG + `assets/ui/theme-tokens.json` delivery wave launched immediately after ratification of this specification. Exact count: **`69` files** (1:1 in `assets/SOURCES.md`).*

| Directory / Asset Class | Canonical Filenames | `viewBox` | Wave 2D (Tier 1) | Phase 2 (Tiers 2–3) |
|---|---|---|:---:|:---:|
| **Faction Crests** (`assets/icons/`) | `crest_freehold_compact.svg`, `crest_sovereign_directorate.svg` | `0 0 64 64` | **2** | — |
| **Units** (`assets/icons/`) | `<unit_id>.svg` *(full canonical ID, e.g. `unit_ins_civic_cell.svg`; matching `data/units/units.json`: 12 insurgent + 5 hegemony in S1)* | `0 0 48 48` | **17** | **+4** (`unit_heg_carrier_wing`, `unit_heg_dreadnought_group`, `unit_heg_siege_barrage`, `unit_heg_worldbreaker_array`) |
| **Missions** (`assets/icons/`) | `mission_<code>.svg` (`S, D, R_start, R_stop, C, I, F, A, B, T, G, P` — `R_start`/`R_stop` disambiguated!) | `0 0 32 32` | **12** | **+4** (`E, H, J, Q` per `ExtendedMissionCode`) |
| **Terrain** (`assets/icons/`) | `terrain_<slug>.svg` (`terrain_arcology.svg`, `terrain_foundry.svg`, `terrain_canopy.svg`, `terrain_badlands.svg`, `terrain_submerged.svg`, `terrain_citadel.svg`) | `0 0 48 48` | **6** | — |
| **Status Icons** (`assets/icons/`) | `status_detected.svg`, `status_wounded.svg`, `status_prisoner.svg`, `status_healing_ready.svg`, `status_concealed_stack.svg`, `status_reaction_available.svg` | `0 0 32 32` | **6** | — |
| **UI Badges** (`assets/ui/`) | `badge_rebellion.svg`, `badge_pdb_up.svg`, `badge_pdb_down.svg`, `badge_hq_hidden.svg`, `badge_hazard.svg` | `0 0 32 32` | **5** | — |
| **Pos/Trp/Cr/Pop Glyphs** (`assets/icons/`) | `pos_weapon.svg`, `pos_object.svg`, `pos_companion.svg`, `trp_insurgent.svg`, `trp_hegemony.svg`, `cr_unique.svg`, `pop_sentry.svg` | `0 0 32 32` | **7** | Bespoke `<pos_id>.svg`, `<trp_id>.svg`, `<cr_id>.svg`, `<pop_id>.svg` |
| **Secrets & Polities** (`assets/icons/`) | `<sec_id>.svg`, `<pol_id>.svg` | `0 0 32 32` | `0` | 10 secrets + 4 polities |
| **Portraits** (`assets/portraits/`) | `portrait_<char_id>.svg` *(full canonical `op_*` / `cmd_*` / `sov_*` ID, stylized geometric vector dossiers)* | `0 0 128 128` | **12** (7 S1 ops + 5 S1 cmds) | +22 ops/cmds + 6 sovereigns |
| **Maps** (`assets/maps/`) | `map_sys_kestrel_reach.svg` (`0 0 1200 800`), `map_prov_rim_corridor.svg` (`0 0 1600 1000`), `map_galaxy_freehold.svg` (`0 0 2000 1200`) | See §9.3 | **1** (`map_sys_kestrel_reach.svg`) | +2 (`map_prov_rim_corridor`, `map_galaxy_freehold`) |
| **Theme Tokens** (`assets/ui/`) | `theme-tokens.json` | n/a | **1** | — |
| **Total Files** | | | **69** | Phase 2 expansion |

**Canonical `terr_*` ↔ `starcell-engine` `EnvironType` / `ActionDeckSection` Mapping (`data/galaxy/sys_kestrel_reach.json`):**

| Lore Terrain ID | `environType` | `actionSection` | Scenario 1 Environ Example(s) |
|---|---|---|---|
| `terr_arcology` | `urban` | `urban` | `env_kestrel_spire` |
| `terr_foundry` | `urban` | `urban` | `env_kestrel_yard`, `env_verdigris_dock` |
| `terr_canopy` | `wild` | `wild` | `env_verdigris_fen`, `env_thalassa_reef` |
| `terr_badlands` | `fire` | `wild` | `env_verdigris_basin` |
| `terr_submerged` | `liquid` | `special` | `env_thalassa_rig` |
| `terr_citadel` | `subterranean` or `air` | `special` | `env_kestrel_vault` (`subterranean`), `env_thalassa_citadel` (`air`) |

### 9.3 Map Projection & Geometry Contract
- **`map_sys_kestrel_reach.svg` (`viewBox="0 0 1200 800"`):** Center `(600, 400)`; central star radius `34`; concentric orbital ring radii **`150`** (`pln_kestrel_prime` at `-90°`), **`245`** (`pln_verdigris` at `30°`), **`340`** (`pln_thalassa_iv` at `150°`); **`planetRadius` bounded to `42–56px` (`< 68px`)** so the `+48px` orbit-box clearance ring stays clear of the `r=34` central star (`116px` center-to-star-rim gap); equal-arc clickable environ wedges (3 wedges per S1 planet = `120°` each).
- **`map_prov_rim_corridor.svg` (`viewBox="0 0 1600 1000"`):** Uniform aspect-preserving affine transform from `LORE_BIBLE.md` §4.3 coordinates (`x ∈ [6, 34]`, `y ∈ [10, 34]`, `100px` margin on all sides):
  - `scale = min(1400 / 28, 800 / 24) = 33.3333`
  - `xOffset = 800 - 20 * scale = 133.3333`
  - `yOffset = 500 - 22 * scale = -233.3333`
  - `px = xOffset + x * scale`, `py = yOffset + y * scale`
- **`map_galaxy_freehold.svg` (`viewBox="0 0 2000 1200"`):** *Normative Precondition:* Canonical `(x, y)` coordinates, inter-province `spaceRoutes`, and province boundary polygons MUST be added to `docs/LORE_BIBLE.md` §4.4 **before** authoring this SVG.

---

## 10. Automated UI/UX Verification Gates

| Gate Level | Automated Suite | Mandatory Pass Criterion |
|---|---|---|
| **PR Fast Gate** | `check-boundaries` + `tsc` + active-union `DecisionPresentation` exhaustiveness | `0` forbidden imports (incl. `node:*` everywhere in `engine/ui/**`; `engine/ai/**` outside allowlisted entries; worker exemption covers `engine/ai/**` ONLY); `100%` of active `ALL_DECISION_KINDS` (`39` Phase 1) mapped with fixture; separate CI check for Phase 2 `REQUIREMENTS_INVENTORY.json` |
| **PR Fast Gate** | `sanitize-svg` + `check-provenance` + license audit | `0` unsafe SVG constructs (`url(#id)` allowed); `100%` bijection between `assets/**` (excl. `SOURCES.md`, `README.md`, `.gitkeep`) and `assets/SOURCES.md` (incl. `theme-tokens.json`); orphan check active in Phase 2; zero copyleft deps (`axe-core` banned; `ISC` amendment tracked per `UX-7`) |
| **PR Fast Gate** | Shared-formula preview parity | All 18 Phase 1 (34 Phase 2) queries match engine resolution on `100%` of golden fixtures, incl. orbital detection boundaries **`0, 2, 3, 4, 5, 7, 8, 10, 11, 12, 13`** & `popular_surge` yield (`2×` surged / `1×` other / `1×` stopped) |
| **PR Fast Gate** | Playwright Core E2E (Chromium) | Scenario 1 setup → victory via mouse AND keyboard-only covering applicable Tier 1 `DecisionKind`s, plus tier-specific scenarios or deterministic fixtures (mouse AND keyboard-only) for every introduced Tier 2–3 `DecisionKind`; `F6` cycling & `Review Board`; stale-draft revalidation; nested interrupt resumption; List View parity; `Skip === Normal` parity; `0` console errors |
| **PR Fast Gate** | **11-Vector Reference-Projector & Raw-Projection Noninterference Suite** | Conditioned on **equal `RoleSetup[r]`** and **identical independently projected permitted views** (from `OBSERVABILITY_MATRIX.md`, never production projector), equal viewer actions, `agentSeed`, and `WorkBudget` with watchdog disabled; injects **all 11 leak mutations**: (1) opponent prompt kind, (2) global revision & action count, (3) event payload & hidden `causeSeq`, (4) legal-action enumeration, (5) reaction-window existence, (6) validation-error oracle, (7) persistent hidden handles, (8) raw scenario/setup disclosure, (9) host seed exposure, (10) deck order, (11) unrevealed HQ. Asserts equality of **the observed seat's raw serialized responses (after canonicalizing independently issued opaque `decisionToken`s, while separately asserting token contents cannot encode hidden state), observed-seat authorized transport/worker messages (separately verifying opponent-worker isolation with a paired-world fixture sending differing AI-private `WireDecisionRequest`s while producing identical human-visible outputs), subscription batches, legal-action ordering, prompt metadata, validation codes**, DOM, ARIA tree, focus, keyboard order, SVG `<title>`s, **client-visible storage/metadata** (excluding host-private opaque archive bytes!), console, Back/reload, dwell duration, tooltips, button order, undo status, and replay metadata — **plus** positive disclosure fixtures (`2 S`, `1 T`/`2 T` owner-selected subversion, concealed-unit elimination, independent `1 I` reveal expiry)! |
| **PR Fast Gate** | **10 Named Adversarial Acceptance Tests** | **`UI-NI-HQ-SILENT-RELOC`** (immutable facts, pins, tracker, overlay, undo & replay identical across silent move), **`UI-HQ-DETECTED-RELOC`** (explicit 2×4 matrix — **previously unrevealed:** `neither → silent (hqRevealed=false)`, `departure-only / arrival-only / both → generic planet sighting(s) only, hqRevealed=false`; **previously revealed:** `neither → silent clear, hqRevealed=false [NO destination confirmation!]`, `departure-only / arrival-only / both → confirm destination strictly upon successful completion, hqRevealed=true [preserving earlier immutable facts]`), **`UI-HQ-FAILED-RECHECK`** (retains origin, consumes cost, interruption cooldown, no additional opponent notice, no arrival roll, and no destination confirmation — preserving any previously authorized departure disclosure from initiation; tested for both detected and undetected departures), **`UI-NI-AI-OVERRUN`** (paired **0, 1, and multiple private prompts** in one public segment; fast vs. controlled overrun cancel at `workerCutoff`, finish fallbacks inside `reservedFallbackBudgetMs`, and publish strictly at `releaseAt` w/o second dwell interval), **`UI-NI-AI-CRASH`** (0, 1 & multiple private prompts incl. pre-first-stream crash & unrecoverable-stall equivalence; zero live fault/restart/fallback hint), **`UI-NI-SAVE-BOUNDARY`** (host-private archive may differ; viewer storage/metadata/recovery and uniform `releaseAt` public-segment save/autosave/quota/fault outcomes & timing identical, including paired-world tests injecting storage quota exhaustion both during an intermediate private AI decision and at the final public checkpoint across differing unpadded private archive lengths), **`UI-NI-RAW-PROJECTION`** (zero global `revision`/`actionCount`/live `secretBaseRevealed`/live `knownSecretBaseLocationId`/hidden parent across wire; authorized opaque `decisionToken` binding/lifecycle; **equal-count concealed stacks with differing military capabilities** leak zero tags/status/filters/sort keys/ARIA in List View & wire!), **`UI-RULE-CAMP-WINDOW`** (sweep after `missions.rearrange` before `missions.assign`; `dissent`/`unrest` auto-removes), **`UI-RULE-PLAYBACK-LOCK`** (paused/replay/historical cannot submit; interrupts drain beats first), **`UI-RULE-DEADLINE`** (configured `deadlineScoreThreshold` overrides tie-break; **`VAR-OB-05` & `VAR-EO-14`** suppress instant predicates AND Permitted Public Inference (b) + belief-overlay contribution against previously confirmed HQ + `0` planets; Tier 1 **`RUL-08`/`RUL-09`** simultaneous victory `explainVictory` fixtures) |
| **Release Gate** | Visual, Contrast & Accessibility Matrix | Computed contrast (`>= 7:1` body, `>= 4.5:1` controls/badges/strokes, `>= 3:1` borders/focus rings); two-tone focus ring check; grayscale screenshot check; `forced-colors`, `reduced-motion`, `200%` zoom (`640×360`), `height <= 480px` compact shell, `320px` reflow, `>= 32px` screen-space targets; per-slice a11y checks |
| **Release Gate** | Dual-Side E2E & Cross-Browser Smoke | Setup → victory from **both** `insurgent` and `hegemony` roles; nightly **Firefox & WebKit** smoke tests |
| **Release Gate** | Role-Filtered Replay & Post-Match Authority | Pre-game-end cursor `n` equals viewer's **pure fold of `events[0..n]`** (zero hidden preload in DOM/memory/storage); host replays recorded decisions without rerunning AI; post-match reveal unlocks strictly upon authoritative terminal confirmation + separate disclosure payload |
| **Release Gate** | Phase 5 Dual-Side Inversion & Screen-Reader Sign-Off | Future `examples/hegemony-default-sandbox/` flips HUD/briefing/tracker symmetrically; manual screen-reader pass signed off |

---

## Appendix A — 19-Row Variant UI Traceability Matrix (`IMPLEMENTATION_PLAN.md` §3.5)

| Variant ID | `RulesetConfig` Flag | Setup & Conflict UI Rules | Gameplay UI, Preview & Superseded-Prompt Impact | UI Fixture ID |
|---|---|---|---|---|
| `VAR-OB-01` | `persistInspectedMobileVisibility` | T1–T3 toggle (`optional_balance`) | Retains `"Revealed (Inspected)"` badge across movement until reset rule fires; updates `lastKnown` indicator | `VAR-OB-01` |
| `VAR-OB-02` | `alternateControlConversion` | T1–T3 toggle (`optional_balance`, `extended_overhaul`) | Updates Planet Control Inspector checklist: requires `insurgent_only` occupation, removes PDB `up` prerequisite (shows all 3 distinguishing cases) | `VAR-OB-02` |
| `VAR-OB-03` | `rebellionPropagationEligibility` | T2–T3; requires Province domino | Highlights eligible secondary worlds in `previewDominoCascade` | `VAR-OB-03` |
| `VAR-OB-04` | `restrictEmergencyCrossProvinceMove` | T3; requires Strategic Assignments | Marks `galactic.emergencyMove` `aria-disabled="true"` outside rule-allowed worlds with public reason | `VAR-OB-04` |
| `VAR-OB-05` | `disableExposedHqInstantDefeat` | T3; requires `hqMode !== "disabled"`; **superseded by `VAR-EO-14`** | Removes exposed-HQ clause from `VictoryConditionAST` tracker across all surfaces **and suppresses Permitted Public Inference (b) & its belief-overlay contribution** | `VAR-OB-05` |
| `VAR-EO-01` | `permanentOperativeEliminationWithCappedSubs` | T1–T3 toggle (`extended_overhaul`) | Displays `"Permanent Elimination"` warning & remaining substitute counter in Roster | `VAR-EO-01` |
| `VAR-EO-02` | `largeBattleCasualtyScaling` | T1–T3 toggle | Updates `previewMilitaryCombat` ordered working with scaled casualty tier | `VAR-EO-02` |
| `VAR-EO-03` | `unitDependentSquadGeneration` | T1–T3 toggle | Displays source-unit squad preview inside `previewMilitaryCombat` | `VAR-EO-03` |
| `VAR-EO-04` | `diceBasedMissionResolution` | T1–T3 toggle | **Replaces `missions.bonusOrder` / C3 bonus-draw preview** in `missions.drawOrStop` with dice-resolution odds card | `VAR-EO-04` |
| `VAR-EO-05` | `expandedMissionEventsAndAbortShield` | T1–T3 toggle | Displays abort-shield protection tag on mission cards & `previewContinueMission` | `VAR-EO-05` |
| `VAR-EO-06` | `alternateLandingBlockadeEligibility` | T2–T3 toggle | Updates `previewOrbitalLanding` eligible blocking-ship badges | `VAR-EO-06` |
| `VAR-EO-07` | `shipOffenseInDefensiveEncounters` | T2–T3 toggle | Shows ship offensive contribution inside defensive `previewSpaceCombat` working | `VAR-EO-07` |
| `VAR-EO-08` | `unifiedOrbitalBattlesAndPdbParticipation` | T2–T3; **conflicts with separate interception stacks** | **Supersedes separate `space.interceptEntryExit` / `space.interceptStationary` prompts** with unified orbital battle UI including PDB participation | `VAR-EO-08` |
| `VAR-EO-09` | `alternateHomeworldPropagation` | T2–T3; requires `populationHomeworlds` | Highlights modified homeworld edges in `previewDominoCascade` | `VAR-EO-09` |
| `VAR-EO-10` | `expandedSovereignActivationAndPolitics` | T2–T3 toggle | Updates sovereign control-state eligibility, political shifts & assassination visibility badges in `province.summonSovereign` | `VAR-EO-10` |
| `VAR-EO-11` | `revisedSecretsAndEvents` | T3 toggle | Displays revised secret/event effect summaries in Inspect & playback beats | `VAR-EO-11` |
| `VAR-EO-12` | `distributedMilitiaRecruitment` | T2–T3 toggle | Enables distributed deployment targets in `province.purchaseUnits` & `galactic.purchaseUnits` | `VAR-EO-12` |
| `VAR-EO-13` | `revisedAtrocityTargetingAndDestruction` | T3 toggle | Updates legal targets & backlash summary in `galactic.declareAtrocity` / `previewAtrocityBacklash` | `VAR-EO-13` |
| `VAR-EO-14` | `graduatedEndgameWithoutInstantVictory` | T3; **supersedes `VAR-OB-05`** | Removes all instant-victory predicates across all surfaces, **suppresses Permitted Public Inference (b) & its belief-overlay contribution**, and displays graduated endgame score ladder from `VictoryConditionAST` | `VAR-EO-14` |

---

## Appendix B — 22-Row Campaign Errata / FAQ UI Traceability Matrix (`IMPLEMENTATION_PLAN.md` §3.4)

*Note: These 22 items map to `IMPLEMENTATION_PLAN.md` §3.4. `starcell-engine`'s Phase 1 registers (`21 ERR-*` and `21 RUL-*`) are independently numbered and preserved without assuming index correspondence.*

| # | Campaign Errata / FAQ Requirement | UI Behavior or `automatic` Resolution | UI Regression Fixture |
|---:|---|---|---|
| 1 | Detection table special marker (Evasion 1 / roll 1) | Displayed explicitly in `previewDetectionOdds` outcome bar & ordered working | `efq_01_detect_special_marker` |
| 2 | Operative combat capture markers (`+7..+10` column) | Displayed in `previewOperativeCombatRound` capture odds & working | `efq_02_opcombat_capture_col` |
| 3 | Wild-environ creature profile (`combat: 6, endurance: 4`) | Inspect & `previewOperativeCombatRound` show canonical stats from `sys_kestrel_reach.json` | `efq_03_wild_creature_stats` |
| 4 | Space characters transferring to starting-turn stacked units | `space.transferCharacters` filters strictly to starting-stack units w/ tooltip | `efq_04_space_char_transfer` |
| 5 | Orbital detection posture/strength rules (`5+3k`, L0 downgrade, intercept excl.) | Exact pip gauge + `"Excluded: Intercepting"` tag + L0/L1–2 labels (§4.2) | `efq_05_orbital_detect_rules` |
| 6 | Orbital secret intel strictly at opposing-search start | Phase Rail & `item.respond`/Inspect never resolve secret intel mid-movement | `efq_06_orbital_secret_timing` |
| 7 | Uncontested departure clearing detection | `previewExposure` shows `"Clears detection"` badge; beat logs clearance | `efq_07_uncontested_departure_clear` |
| 8 | All-in military search reveal vs. specialist ambush | `search.declare` warns `"Reveals ALL friendly military"`; ambush tag shown only on character search | `efq_08_military_search_ambush` |
| 9 | Aborted Diplomacy/Coup & Sovereign Summoning never cause rebellion | Explicit note in `missions.bankOrContinue` / `province.summonSovereign` previews | `efq_09_abort_no_rebellion` |
| 10 | Start-of-Insurgent-missions atomic possession transfer | `missions.rearrange` presented before `camp.sweep` and `missions.assign` with stack-limit validation | `efq_10_atomic_rearrange_window` |
| 11 | Companion hiding-exclusion vs. passenger-capacity inclusion | Roster & `previewSearchOdds` exclude companions from hiding size; `previewHyperjump`/transport counts them | `efq_11_companion_hiding_vs_pax` |
| 12 | Owner-only piloting (`navigation >= 1`) | Transport picker marks non-owners / `Nav 0` `aria-disabled="true"` with explicit public reason | `efq_12_owner_only_pilot` |
| 13 | Voluntary PDB reduction | `ops.begin_movement` / `galactic.adjustPdbPosture` w/ second confirmation | `efq_13_voluntary_pdb_reduce` |
| 14 | Stop Rebellion legal on `insurgent_state` | `missions.assign` enables Stop Rebellion on both `in_rebellion` & `insurgent_state` | `efq_14_stop_rebellion_insurgent_state` |
| 15 | `expended_to_pool` vs. detected same-planet sole-combatant victor choice | `previewItemUse` shows pool return; `opcombat.resolveDisabled` offers capture/kill | `efq_15_expendable_disable_sole` |
| 16 | Scanner doubly-suppressed L0 `down` (`10` strength threshold) | Orbital Detection gauge displays `10 / 13` pips when scanner active | `efq_16_scanner_double_suppress` |
| 17 | Scrambler flat `+4` stealth vs. multiple searchers | `previewSearchOdds` displays single flat `+4` (even with 2 searchers) | `efq_17_scrambler_flat_plus4` |
| 18 | Capital-loss PDB lockout | `galactic.adjustPdbPosture` `aria-disabled="true"` across affected province w/ banner | `efq_18_capital_loss_pdb_lockout` |
| 19 | Unpaid elite veteran-replacement-or-removal | `explainUpkeepObligations` flags downgrade vs. permanent removal (empty pool) | `efq_19_unpaid_elite_upkeep` |
| 20 | Prisoner healing vs. interrogation exclusivity | `turn.heal` / `galactic.questionPrisoner` show `"Disturbing blocks healing"` (automatic in T1 per `ERR-21`) | `efq_20_prisoner_heal_vs_interrogate` |
| 21 | Defeated unique creature non-recurrence | Inspect shows `"Eliminated (does not recur)"`; automatic resolution executes the **event's declared fallback** (sentry profile OR no-encounter/redraw per declarative event spec) | `efq_21_unique_creature_nonrecur` |
| 22 | Archive-discovered trap total removal | `galactic.archiveRemoveTrap` performs **mandatory total permanent trap removal** (`passLabel: null`) w/ confirmation | `efq_22_archive_trap_removal` |
