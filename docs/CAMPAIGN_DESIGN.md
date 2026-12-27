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

Per [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) §2.2, *Freehold Protocol* ships with three escalating scenarios locked to Starcell Engine's three mechanical tiers:

1. **Scenario 1 — "First Spark" (`star_system`, Tier 1, `hqMode: "disabled"`):**
   - Authored inside the 5-system **Kestrel Marches** border sector as lore background geography; **plays on 1 active star system (`sys_kestrel_reach`) with exactly 3 active planets** (`pln_kestrel_prime`, `pln_verdigris`, `pln_thalassa_iv`).
   - Covers all 6 terrain specializations mapped to `urban` | `wild` | `special` environs, initial PDB levels/postures, loyalty tracks, local populace profiles, unique fauna, and Tier 1 covert missions.
   - Ideal for learning covert operations, planetary environs, opposing search sweeps, and verifying early engine milestones.
2. **Scenario 2 — "Rim Corridor" (`province`, Tier 2, `hqMode: "relocatable_extension"`):**
   - **1 full regional province (`prov_rim_corridor`, 12 star systems)** including `sys_kestrel_reach`, the provincial capital (`pln_vanguard_station`), inter-system hyperjump corridors, star-faring polities (`pol_velari`, `pol_korran`), regional sovereigns, orbital interception, and mid-scale fleet actions.
   - Uses full Tier 2 Province mechanics **plus** the opt-in `relocatable_extension` Hidden HQ module.
3. **Scenario 3 — "Freehold Protocol" (`galactic`, Tier 3, `hqMode: "relocatable_extension"` default & `"fixed_baseline"` classic preset):**
   - **Full 4-province, 32-system galactic map** (`prov_core_meridian`, `prov_rim_corridor`, `prov_iron_veil`, `prov_drift_expanse`), complete 20-operative Freehold and 14-commander Directorate rosters, 6 regional sovereigns, 10 planetary secret archetypes, Galactic Events, Strategic Assignments, taxation/maintenance, and long-horizon victory conditions.

## Future Hegemony Campaign Compatibility

All faction, galaxy, unit, possession, and character definitions in `docs/LORE_BIBLE.md` and `data/` are kept structurally clean and role-symmetric so the future **Hegemony-focused sibling campaign** (`defaultPlayerRole: "hegemony"`) can reuse the shared universe from the Sovereign Directorate's vantage point on the exact same Starcell Engine data contract. See [HEGEMONY_CAMPAIGN_SEED.md](HEGEMONY_CAMPAIGN_SEED.md).
