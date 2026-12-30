# Campaign Design — Freehold Protocol

## Core Premise & Player Perspective

**Freehold Protocol** is designed primarily around the **Insurgent / Freehold Compact** experience (`defaultPlayerRole: "insurgent"`), pitting a human Freehold commander against Starcell Engine's **Hegemony / Sovereign Directorate AI**.

You start outgunned, scattered, and operating from the shadows:
- Protect and relocate your **hidden Command Cell (HQ)** as Directorate patrol sweeps tighten.
- Dispatch small teams of **named operatives** on high-stakes missions—diplomacy, intelligence gathering, sabotage, recruitment, and prison breaks.
- Shift **planetary loyalties** from subjugated or neutral toward open rebellion and trigger star-faring polity cascades.
- Survive orbital blockades, Planetary Defense Bases (PDBs), garrison sweeps, and counter-insurgency hunters until the Freehold Compact achieves a decisive political or military victory.

*(Note: Because Starcell Engine treats both roles symmetrically, `playableRoles` declares both `insurgent` and `hegemony` for dual-side AI self-play, Arena balance testing, and PvP. A dedicated **Hegemony-focused sibling campaign**—with Sovereign Directorate narrative framing, briefings, and regime-centric scenarios—is seeded in [HEGEMONY_CAMPAIGN_SEED.md](HEGEMONY_CAMPAIGN_SEED.md) for a future companion repository.)*

## Locked Tiered Scenario Ladder

Per [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) §2.2, *Freehold Protocol* ships with three escalating tiers across seven declarative scenario files:

1. **Tier 1 — Kestrel Reach (`star_system`, `hqMode` disabled):**
   - **First Spark (`scn_first_spark.json`)** — Introductory 6-turn early uprising (`recommendedTutorial: true`, PDBs 1/0/0 Up, 6 VP threshold).
   - **Kestrel Flashpoint (`scn_kestrel_flashpoint.json`)** — Escalated 7-turn late uprising with Verdigris already under Compact control, Kestrel Prime at Level 2 Up, scheduled Directorate reinforcements on turns 2/4/6, and 17 VP threshold.
   - **First Spark Classic (`scn_first_spark_classic.json`)** & **Kestrel Flashpoint Classic (`scn_kestrel_flashpoint_classic.json`)** — Hard / Very Hard Classic-Format Challenge presets featuring austere starting rosters, elite officers, PDB levels (`2/1/0` and `2/1/1`), zero starting gear, and steep asymmetric victory thresholds (`12` and `20` VP) on Kestrel Reach's original 3-world / 6-terrain geography and shared 24-item possession catalog.
   - Authored inside the 5-system **Kestrel Marches** border sector as lore background geography; plays on **1 active star system (`sys_kestrel_reach`) with 3 active planets** (`pln_kestrel_prime`, `pln_verdigris`, `pln_thalassa_iv`), covering all 6 terrain specializations mapped to `urban` | `wild` | `special` environs (`fire` → `special`).
2. **Tier 2 — "Rim Corridor" (`scn_rim_corridor.json`, `province`, `hqMode: "relocatable_extension"`):**
   - **1 full regional province (`prov_rim_corridor`, 12 star systems)** including `sys_kestrel_reach`, the provincial capital (`pln_vanguard_station`), inter-system hyperjump corridors, star-faring polities (`pol_velari`, `pol_korran`), regional sovereigns, orbital interception, and mid-scale fleet actions.
   - Uses full Tier 2 Province mechanics **plus** the opt-in `relocatable_extension` Hidden Command Cell (HQ) module.
3. **Tier 3 — "Freehold Protocol" (`scn_freehold_protocol.json` & `scn_freehold_protocol_classic.json`, `galactic`, `hqMode: "relocatable_extension"` default & `"fixed_baseline"` classic preset):**
   - **Full 4-province, 32-system galactic map** (`prov_core_meridian`, `prov_rim_corridor`, `prov_iron_veil`, `prov_drift_expanse`), complete 20-operative Freehold and 14-commander Directorate rosters, 6 regional sovereigns, 10 planetary secret archetypes, Galactic Events, Strategic Assignments, taxation/maintenance, and long-horizon victory conditions.

## Future Hegemony Campaign Compatibility

All faction, galaxy, unit, possession, and character definitions in `docs/LORE_BIBLE.md` and `data/` are kept structurally clean and role-symmetric so the future **Hegemony-focused sibling campaign** (`defaultPlayerRole: "hegemony"`) can reuse the shared universe from the Sovereign Directorate's vantage point on the exact same Starcell Engine data contract. See [HEGEMONY_CAMPAIGN_SEED.md](HEGEMONY_CAMPAIGN_SEED.md).
