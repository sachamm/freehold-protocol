# Campaign Design — Freehold Protocol (Star System Edition)

## Core Premise & Player Perspective

**Freehold Protocol** is designed primarily around the **Insurgent / Freehold Compact** experience (`defaultPlayerRole: "insurgent"`), pitting a human Freehold commander against Starcell Engine's **Hegemony / Sovereign Directorate AI** across the three worlds of **Kestrel Reach** (`sys_kestrel_reach`).

You start outgunned and covert:
- Slip past orbital **Planetary Defense Bases (PDBs)** aboard small courier transports.
- Dispatch small teams of **named operatives** on high-stakes missions—diplomacy, intelligence gathering, sabotage, recruitment, and prison breaks.
- Shift **planetary loyalties** from loyal, neutral, or dissenting toward Unrest and spark open rebellions across three distinct worlds and nine environs.
- Survive opposing searches, local populace encounters, fauna/sentry hazards, and Directorate reinforcements until the Compact secures an instant-control victory or meets its VP threshold at the turn limit.

*(Note: Because Starcell Engine treats both roles symmetrically, `playableRoles` declares both `insurgent` and `hegemony` for dual-side AI self-play, Arena balance testing, and PvP. Multi-tier Province / Galactic expansion prototypes are archived separately on local branch `archive/full-3-tier-campaign`.)*

## Star System Scenario Lineup

All three playable scenarios share **1 active star system (`sys_kestrel_reach`)**, **3 planets** (`pln_kestrel_prime`, `pln_verdigris`, `pln_thalassa_iv`), **9 environs** spanning all 6 terrain specializations mapped to `urban` | `wild` | `special` action sections (`fire` → `special`), the 30-card Action Deck, 19 Star System mission definitions, 24 possessions, 8 transports, 12 characters, and 15 unit templates (`tier: "star_system"`, `hqMode` disabled):

1. **First Spark (`scn_first_spark.json`)** — Introductory 6-turn early uprising (`recommendedTutorial: true`, PDBs 1/0/0 Up, loyalties 0/−1/+1, 6 VP threshold; instant victory for controlling 2 worlds). Each world entering rebellion queues 1 Directorate Patrol Corvette.
2. **Kestrel Flashpoint (`scn_kestrel_flashpoint.json`)** — Escalated 7-turn late uprising with Verdigris already under Compact control (Level 1 Up), Kestrel Prime fortified to Level 2 Up, Thalassa IV at Level 0 Up, scheduled Directorate Line Regiment reinforcements on turns 2/4/6 (replaced by a Patrol Corvette if a base is repaired on that even turn), and a 17 VP threshold (instant victory for Kestrel Prime plus 1 other world).
3. **First Spark (Classic) (`scn_first_spark_classic.json`)** — Hard Classic-Format Challenge preset featuring 3 Compact operatives aboard *Salt Needle*, zero starting gear, elite Directorate officer *Captain Drake* plus *Agent Ruth*, PDBs 2/1/0 Up, loyalties 0/+1/+2, Line Regiment rebellion reinforcements, and a 12 VP threshold (with instant control of any single world as the primary Compact victory route).

## Repository Boundary & Verification

Per Approach #3 ([CLEAN_ROOM_AND_LEGAL.md](CLEAN_ROOM_AND_LEGAL.md)), this repository holds strictly declarative JSON (`campaign.json`, `data/**`, `tests/balance/*.json`), original prose (`docs/**`), and sanitized media (`assets/**` + `assets/SOURCES.md`) with zero executable JS/TS code. CI pins `starcell-engine` via `starcell-engine.lock.json` and runs:
- Repository boundary check (zero `.js/.ts/.mjs/.cjs/.mts/.cts` files)
- `validate-campaign.js`, `check-clean-room.js --mode campaign`, `sanitize-svg.js`, `check-provenance.js` (1:1 bijection; `--check-orphans` deferred for the 28 convention-named or reserved Star System UI chrome, terrain, status, generic fallback, and encounter SVGs), and `check-deck-balance.js`
- `smoke-tiers.js --seeds 5` across all 3 Star System scenarios
