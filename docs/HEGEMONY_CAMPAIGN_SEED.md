# Hegemony Campaign Seed — Sovereign Directorate Perspective

> **Purpose:** Clean-room shared-universe handoff seed for the planned sibling **Hegemony-focused campaign repository** running on **[Starcell Engine](https://github.com/sachamm/starcell-engine)** (`defaultPlayerRole: "hegemony"`). Every identifier and lore hook below conforms strictly to [CLEAN_ROOM_AND_LEGAL.md](CLEAN_ROOM_AND_LEGAL.md) and [LORE_BIBLE.md](LORE_BIBLE.md).

---

## 1. Perspective Flip & Strategic Premise

Whereas *Freehold Protocol* places the human player in command of **The Freehold Compact** (`defaultPlayerRole: "insurgent"`), the sibling Hegemony campaign flips the lens to **The Sovereign Directorate** (`defaultPlayerRole: "hegemony"`):

- **Player Fantasy:** You are the theater command authority answering to the Central Government Seat on **Aurelia Prime** (`pln_aurelia_prime`). Your mandate is to preserve provincial cohesion, maintain Planetary Defense Bases (PDBs), coordinate Strategic Assignments, balance tax extraction against loyalty backlash, and hunt down the Compact's elusive Command Cell before rimward uprisings fracture the realm.
- **Asymmetric Tension:** You hold overwhelming initial orbital and garrison superiority, yet full taxation risks unrest (while reduced taxation preserves loyalty at lower revenue), every unpaid maintenance cycle erodes elite formations (`unit_heg_iron_vanguard` and `unit_heg_dreadnought_group`) and Level 2 PDBs, and every all-in military sweep reveals your force dispositions to an adaptive Insurgent AI.
- **Tone:** Crisp administrative orders, Internal Security Directorate (ISD) intelligence dossiers, naval fleet dispatches, and political triage reports—never glorifying third-party franchises or violating clean-room originality.

---

## 2. Starcell Engine Compatibility Contract (`defaultPlayerRole: "hegemony"`)

Per [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) invariant **R10**, `starcell-engine` treats `insurgent` and `hegemony` symmetrically. The sibling repository requires **zero engine forks or code changes** and simply sets:

```json
{
  "defaultPlayerRole": "hegemony",
  "playableRoles": ["hegemony", "insurgent"]
}
```

Key engine integration guarantees:
- **HUD & Briefing Inversion:** UI chrome, faction palette (`#9E2A2B` Directorate Crimson solid crest/badge fill paired with `#74B4FF` Directorate Sky Stroke for dark-surface text/strokes, `#2E3A46` Slate Iron, and `#C29B57` Authority Brass per [UI_UX_SPEC.md](UI_UX_SPEC.md) §7.1), turn banners, and briefing panels automatically orient around `hegemony` (to be verified in Phase 5 against `starcell-engine/examples/hegemony-default-sandbox/`).
- **Opponent AI:** Starcell Engine's symmetric **Insurgent AI** (`PlayerAgentV2` with second-order HQ posterior tracking, mixed-strategy HQ placement/relocation, and beam mission portfolio planning) serves as the default opponent across `Novice`, `Standard`, `Veteran`, and `Expert` tiers.
- **Schema & Tooling Parity:** Uses the identical `starcell-engine` JSON Schema (`0.2.0` → `1.0.0`), `starcell-engine.lock.json` pinning, and CI CLIs (`validate-campaign`, `check-clean-room --mode campaign`, `check-provenance`, `sanitize-svg`, `check-deck-balance`, `smoke-tiers`).
- **Zero Executable Code:** Maintains the strict Approach #3 boundary—strictly declarative JSON, prose, Arena benchmark configs, and sanitized media.

---

## 3. Shared Canonical Universe IDs (Reusable Directly from `LORE_BIBLE.md`)

To enable cross-pack familiarity and effortless content sharing, the sibling campaign may reuse the canonical `snake_case` slugs defined in [LORE_BIBLE.md](LORE_BIBLE.md):

- **Factions:** `faction_sovereign_directorate` (`hegemony`, player default) vs. `faction_freehold_compact` (`insurgent`, AI default).
- **Provinces (4) & Star Systems (32):**
  - `prov_core_meridian` (`sys_aurelia` / `pln_aurelia_prime` Central Seat & First Province Capital, plus 7 systems)
  - `prov_rim_corridor` (`sys_vanguard_gate` / `pln_vanguard_station` Capital, `sys_kestrel_reach`, plus 10 systems)
  - `prov_iron_veil` (`sys_khorvath` / `pln_khorvath_forge` Capital, `sys_tethys`, plus 4 systems)
  - `prov_drift_expanse` (`sys_solis` / `pln_solis_haven` Capital, `sys_syra_reach`, plus 4 systems)
- **Star-Faring Polities (4):** `pol_velari` (`pln_velar_prime`), `pol_korran` (`pln_korra_forge`), `pol_syrani` (`pln_syra_spire`), `pol_tethyan` (`pln_tethys_deep`).
- **Directorate Commanders & Agents (14):** `cmd_marcus_halden`, `cmd_veronica_kess`, `cmd_aldrich_vorn`, `cmd_helena_drake`, `cmd_cassian_ruth`, `cmd_tiberius_varn`, `cmd_sylvia_marn`, `cmd_gideon_khor`, `cmd_nadia_crane`, `cmd_octavius_greene`, `cmd_beatrice_lor`, `cmd_darius_kane`, `cmd_valeria_sorn`, `cmd_lorenz_falk`.
- **Freehold Compact Operatives (20) & Sovereigns (6):** Full opponent roster (`op_talia_voss` through `op_malik_orv`) and all 6 regional sovereigns (`sov_archon_verek` through `sov_oracle_nyx`).
- **Directorate Military Units & Transports:** `unit_heg_militia`, `unit_heg_line_regiment`, `unit_heg_iron_vanguard`, `unit_heg_isd_hunters`, `unit_heg_patrol_corvette`, `unit_heg_carrier_wing`, `unit_heg_dreadnought_group`, `unit_heg_siege_barrage`, `unit_heg_worldbreaker_array`, plus transports `trp_dir_courier_alpha`, `trp_dir_inquisitor_yacht`, `trp_dir_pool_cutter`, `trp_dir_pool_shuttle`.
- **Possessions & Terrain:** All 6 terrain specializations (`terr_arcology`, `terr_foundry`, `terr_badlands`, `terr_canopy`, `terr_submerged`, `terr_citadel`) and all 24 possessions (including `pos_orbital_relay_slate` as `classificationByProfile.faq.kind: "object"`).

---

## 4. Suggested Hegemony-Centric Scenario Hooks

Mirroring Starcell Engine's three mechanical tiers, the sibling campaign can launch with three Directorate-framed scenarios:

1. **Tier 1 (`star_system`, `hqMode: "disabled"`) — "Cordon Protocol":**
   - Set in `sys_kestrel_reach` (3 active planets: `pln_kestrel_prime`, `pln_verdigris`, `pln_thalassa_iv`).
   - Sector Marshal Halden (`cmd_marcus_halden`) and Inquisitor Kess (`cmd_veronica_kess`) must contain an emerging unrest outbreak before dockyard cells flip `pln_verdigris` and trigger a system-wide rebellion.
2. **Tier 2 (`province`, `hqMode: "relocatable_extension"`) — "Iron Containment":**
   - Set across `prov_iron_veil` (or `prov_rim_corridor`), casting High Admiral Breyer (`cmd_tiberius_varn`) and Prefect Marn (`cmd_sylvia_marn`) in a counter-insurgency sweep to lock down Korran foundry lanes, prevent a `pol_korran` domino cascade, and pinpoint a relocatable Compact Command Cell via coordinated **HQ Sweeps**.
3. **Tier 3 (`galactic`, `hqMode: "relocatable_extension"` & `"fixed_baseline"`) — "Meridian Mandate":**
   - Full 4-province, 32-system galactic campaign from the Central Seat (`pln_aurelia_prime`).
   - Grand Marshal Greene (`cmd_octavius_greene`) and Director Lor (`cmd_beatrice_lor`) manage the 14-card Strategic Assignment queue, provincial taxation vs. unrest, compulsory elite upkeep, prisoner interrogations, and high-stakes Atrocity Protocol dilemmas to keep Freehold territorial VP below `26` through Game Turn 20—or achieve an instant counter-insurgency victory by neutralizing all Freehold operatives or exposing the Command Cell while the Compact controls zero planets.
