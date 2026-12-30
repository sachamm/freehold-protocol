# Lore Bible — Freehold Protocol (Star System Edition)

> **Canonical Source of Truth:** Every name, faction, star system, planet, environ, operative, commander, unit, possession, transport, creature, and populace profile in this document is **100% original** and generated to match the authoritative declarative JSON files under `data/`. See [CLEAN_ROOM_AND_LEGAL.md](CLEAN_ROOM_AND_LEGAL.md) before adding or modifying entries.

---

## 1. Tone, Visual Identity & Naming Conventions

### 1.1 Setting Pillars
- **Asymmetric Frontier Insurgency:** Small, resourceful cells of diplomats, scouts, smugglers, and defectors fighting an entrenched administrative regime across the three worlds of Kestrel Reach.
- **Political & Personal Stakes:** Operations are decided as much by whispered treaties, covert intelligence, sabotage, and popular uprisings as by military force.
- **Retro-Tactile Clarity:** Crisp orbital charts, unmistakable faction silhouettes, high-contrast tokens, and terse briefing text.

### 1.2 Palette Tokens

| Token Group | Role / Context | Hex Token | Visual Motif & Usage |
|---|---|---|---|
| **Freehold Amber** | `insurgent` solid crest fill | `#D9822B` | Crest (`crest_freehold_compact`): open-ring compass star bisected by a broken meridian line |
| **Freehold Amber Stroke** | `insurgent` dark-surface UI | `#F0A43A` | Faction primary (`factions.json`), high-contrast dark-surface borders |
| **Signal Gold** | `insurgent` highlight | `#F2B94B` | Active cell markers, uprising banners, operative trim |
| **Directorate Crimson** | `hegemony` solid crest fill | `#9E2A2B` | Crest (`crest_sovereign_directorate`): hexagonal plumb-line seal inside a locked orbital reticle |
| **Directorate Sky Stroke** | `hegemony` dark-surface UI | `#74B4FF` | Faction primary (`factions.json`), high-contrast dark-surface borders |
| **Authority Brass** | `hegemony` accent | `#C29B57` | Directorate insignia and officer trim |
| **Star Chart Obsidian** | Neutral map canvas | `#0B0F14` | Deep-space backdrop |
| **Rebellion Coral** | Political state alert | `#F16A6F` | Active rebellion badges on dark surfaces |

### 1.3 Naming & Canonical ID Conventions
- **Canonical IDs:** Lowercase ASCII `snake_case` (`^[a-z][a-z0-9_]*$`), unique across canonical entity definitions, with domain prefixes (`sys_`, `pln_`, `env_`, `op_`, `cmd_`, `unit_`, `pos_`, `trp_`, `cr_`, `pop_`, `mis_`, `scn_`, `trait_`, `mode_`, `reinf_`, `orb_`, `fp_act_`, `fp_ev_`). *(Exceptions: shared Action Deck event keys `fp_ev_*` may be reused across multiple cards, choice option IDs in missions and Action Deck events such as `suppress_pdb_grid` and `disrupt_garrison_unit` are locally scoped, and `detected_enemy_search` is an engine-reserved event ID.)*
- **Strict Originality:** Refer to the factions exclusively as **The Freehold Compact** (`insurgent`) and **The Sovereign Directorate** (`hegemony`).

---

## 2. Core Factions & Terminology

- **The Freehold Compact (`insurgent`):** A decentralized coalition of rimward charter worlds, free-port syndicates, and defected officers operating across Kestrel Reach to ignite self-rule.
- **The Sovereign Directorate (`hegemony`):** An entrenched core-world administrative autocracy projecting orbital control through Planetary Defense Bases (PDBs), garrisons, and Internal Security Directorate (ISD) investigators.
- **PDB (Planetary Defense Base):** Orbital-surface defense network (`level 0..2`, posture `up` or `down`) governing orbital detection, Defense Base fire, and surface control.
- **Loyalty Track:** Ranges from Unrest (`−2`), Dissent (`−1`), Neutral (`0`), Loyal (`+1`), to Patriotic (`+2`).
- **Kestrel Marches:** The rimward border sector surrounding Kestrel Reach.
- **Velari:** Frontier astrogator guild famed for miniature telemetry companions.
- **Syrani:** Archive scribes and automaton artisans prized for diplomatic verification devices.

---

## 3. Six Terrain Specializations

| Terrain Archetype | Mechanical `environType` | Action Section | Setting Description |
|---|---|---|---|
| Arcology Sprawl | `urban` | `urban` | Dense stacked civic towers, transit concourses, and crowded plazas. |
| Industrial Foundry | `urban` | `urban` | Orbital-fed cargo drydocks, refineries, and staging aprons. |
| Cinder Badlands | `fire` | `special` | Dust-scoured strip-mine canyons and hot basalt flats with sparse shelter. |
| Deep Canopy | `wild` | `wild` | Bioluminescent jungle hollows and tangled wetland ridges. |
| Abyssal Trench | `liquid` | `special` | Pressure-sealed benthic hydro-refineries and deep listening arrays. |
| Highland Citadel | `subterranean` or `air` | `special` | Fortified subterranean vaults and high-altitude sea-stack beacons. |

---

## 4. Kestrel Reach Geography (`sys_kestrel_reach`)

All three Star System scenarios play on **Kestrel Reach** (`sys_kestrel_reach`) — **3 planets** and **9 environs**.

### 4.1 Planets

| Planet ID | Name | First Spark Init Loyalty | Kestrel Flashpoint Init Loyalty | Default PDB | Populace Profile |
|---|---|---|---|---|---|
| `pln_kestrel_prime` | Kestrel Prime | 0 | −1 | Level 1 | `pop_free_stevedores` |
| `pln_verdigris` | Verdigris | −1 | −2 (Compact) | Level 0 | `pop_canopy_foragers` |
| `pln_thalassa_iv` | Thalassa IV | +1 | 0 | Level 0 | `pop_pelagic_divers` |

*(Scenario overrides: **Kestrel Flashpoint** sets Kestrel Prime to Level 2 Up and Verdigris to Compact-controlled Level 1 Up; **First Spark (Classic)** sets Kestrel Prime 0 / Level 2 Up, Verdigris +1 / Level 1 Up, and Thalassa IV +2 / Level 0 Up.)*

### 4.2 Environs (9)

| Environ ID | Planet | Name | `environType` | `actionSection` | Size | Resource | Coup | Hiding | Search Mod | HQ Eligible | Creature |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `env_kestrel_spire` | Kestrel Prime | Kestrel Spire | `urban` | `urban` | 3 | 3 | 2 | 4 | 0 | Yes | — |
| `env_kestrel_yard` | Kestrel Prime | Dockyard Nine | `urban` | `urban` | 2 | 2 | 1 | 3 | 0 | Yes | — |
| `env_kestrel_vault` | Kestrel Prime | High Meridian Vault | `subterranean` | `special` | 2 | 2 | 2 | 2 | +1 | No | — |
| `env_verdigris_dock` | Verdigris | Timberline Pad | `urban` | `urban` | 2 | 2 | 1 | 3 | 0 | Yes | — |
| `env_verdigris_fen` | Verdigris | Thornmaw Fen | `wild` | `wild` | 3 | 2 | — | 5 | −1 | Yes | `cr_thornmaw_matriarch` |
| `env_verdigris_basin` | Verdigris | Rustwater Basin | `fire` | `special` | 2 | 1 | — | 4 | −1 | Yes | — |
| `env_thalassa_rig` | Thalassa IV | Rig Pelagos | `liquid` | `special` | 3 | 3 | 1 | 3 | 0 | Yes | — |
| `env_thalassa_reef` | Thalassa IV | Glasskelp Atoll | `wild` | `wild` | 2 | 1 | — | 4 | −1 | Yes | — |
| `env_thalassa_citadel` | Thalassa IV | Watchtower Crag | `air` | `special` | 2 | 1 | 1 | 2 | +1 | No | — |

*(Note: `Hiding`, `Search Mod`, and `HQ Eligible` are catalog metadata columns unused by Star System rules.)*

---

## 5. Star System Roster (12 Characters)

| ID | Name | Role | Comb | End | Int | Lead (G/S) | Dip | Nav | Evasion | Home Planet | Sig. Transport |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `op_talia_voss` | Talia Voss | `insurgent` | 3 | 4 | 3 | 3 (3/2) | 4 | 2 | 3 | Kestrel Prime | — |
| `op_bren_kalloway` | Bren Kalloway | `insurgent` | 3 | 3 | 4 | 2 (2/1) | 1 | 2 | 3 | Verdigris | — |
| `op_mira_solen` | Mira Solen | `insurgent` | 6 | 5 | 2 | 3 (3/1) | 1 | 2 | 2 | Thalassa IV | `trp_salt_needle` |
| `op_corin_hale` | Corin Hale | `insurgent` | 3 | 3 | 3 | 1 (1/3) | 2 | 4 | 4 | Kestrel Prime | — |
| `op_vesper_lin` | Vesper Tarn | `insurgent` | 4 | 3 | 4 | 1 (1/1) | 1 | 2 | 4 | Kestrel Prime | — |
| `op_dax_morr` | Dax Morr | `insurgent` | 5 | 4 | 2 | 2 (2/1) | 1 | 2 | 2 | Verdigris | — |
| `op_sera_kade` | Sera Kade | `insurgent` | 2 | 4 | 4 | 1 (1/1) | 3 | 1 | 3 | Thalassa IV | — |
| `cmd_marcus_halden` | Sector Marshal Halden | `hegemony` | 5 | 5 | 3 | 4 (4/2) | 2 | 2 | 2 | — | — |
| `cmd_veronica_kess` | Inquisitor Kess | `hegemony` | 4 | 4 | 4 | 2 (2/1) | 1 | 2 | 3 | — | — |
| `cmd_aldrich_vorn` | Commissar Vorn | `hegemony` | 3 | 4 | 3 | 3 (3/1) | 4 | 1 | 2 | — | — |
| `cmd_helena_drake` | Captain Drake | `hegemony` | 4 | 4 | 3 | 3 (2/4) | 2 | 4 | 3 | — | — |
| `cmd_cassian_ruth` | Agent Ruth | `hegemony` | 5 | 4 | 4 | 1 (1/1) | 1 | 3 | 3 | — | — |

*(Roster notes: `op_sera_kade` carries the active `Field Triage` trait (`turn_start` stack healing); `cmd_marcus_halden`, `cmd_veronica_kess`, and `cmd_helena_drake` carry `eliteOfficer: true`; `op_vesper_lin` is the legacy canonical ID for Vesper Tarn.)*

---

## 6. Star System Units (15 Templates)

| ID | Name | Role | Class | Environ | Space | Mobile | FP Cost | Pool Limit | Recruitment Sources |
|---|---|---|---|---|---|---|---|---|---|
| `unit_heg_militia` | Directorate Militia | `hegemony` | `garrison` | 1 | 0 | No | 1 | 24 | resource_track, force_points, off_map_reinforcement |
| `unit_heg_patrol_corvette` | Patrol Corvette | `hegemony` | `space` | 1 | 2 | Yes | 2 | 12 | resource_track, force_points, off_map_reinforcement |
| `unit_heg_line_regiment` | Line Regiment | `hegemony` | `ground` | 3 | 2 | Yes | 3 | 14 | resource_track, force_points, off_map_reinforcement |
| `unit_ins_uprising_militia` | Uprising Militia | `insurgent` | `detachment` | 1 | 0 | No | 1 | 12 | uprising |
| `unit_ins_canopy_militia` | Canopy Uprising Militia | `insurgent` | `detachment` | 1 | 0 | No | 1 | 8 | uprising |
| `unit_ins_pelagic_militia` | Pelagic Uprising Militia | `insurgent` | `detachment` | 1 | 0 | No | 1 | 8 | uprising |
| `unit_ins_vault_militia` | Citadel Uprising Militia | `insurgent` | `detachment` | 1 | 0 | No | 1 | 8 | uprising |
| `unit_ins_badlands_militia` | Badlands Uprising Militia | `insurgent` | `detachment` | 1 | 0 | No | 1 | 8 | uprising |
| `unit_ins_crag_militia` | Watchtower Uprising Militia | `insurgent` | `detachment` | 1 | 0 | No | 1 | 8 | uprising |
| `unit_ins_civic_cell` | Civic Insurgent Cell | `insurgent` | `detachment` | 2 | 1 | Yes | 3 | 8 | resource_track, force_points |
| `unit_ins_frontier_rangers` | Frontier Rangers | `insurgent` | `detachment` | 2 | 1 | Yes | 3 | 8 | resource_track, force_points |
| `unit_ins_underlevel_runners` | Underlevel Runners | `insurgent` | `detachment` | 2 | 1 | Yes | 3 | 8 | resource_track, force_points |
| `unit_ins_tidebreak_crew` | Tidebreak Crew | `insurgent` | `detachment` | 2 | 1 | Yes | 3 | 8 | resource_track, force_points |
| `unit_ins_ridgewind_detachment` | Ridgewind Detachment | `insurgent` | `detachment` | 2 | 1 | Yes | 3 | 8 | resource_track, force_points |
| `unit_ins_badlands_raiders` | Badlands Raider Column | `insurgent` | `detachment` | 2 | 1 | Yes | 3 | 6 | resource_track, force_points |

---

## 7. Possessions (24) & Transports (8)

### 7.1 Possessions

| ID | Name | Kind (`faq` / `as_printed`) | Lifecycle | Key Effect Summary |
|---|---|---|---|---|
| `pos_arc_carbine` | Arc Carbine | `weapon` | `reusable` | Permanent +1 Combat in operative encounters. |
| `pos_pulse_sabre` | Pulse Sabre | `weapon` | `reusable` | Permanent +2 Combat in Hand-to-Hand mode. |
| `pos_monowire_garrote` | Monowire Garrote | `weapon` | `reusable` | +2 Targeted Elimination (A) bonus draws and +1 attacking Hand-to-Hand Combat. |
| `pos_breach_charges` | Breach Charges | `weapon` | `expended_to_pool` | +2 Cell Sabotage draws, or flip an opponent Defense Base Down once a mission-phase fight reaches round 2. Single use; returns to the pool. |
| `pos_needle_pistol` | Needle Pistol | `weapon` | `reusable` | Permanent +1 Combat and +1 Hiding against searches. |
| `pos_stasis_bolas` | Stasis Bolas | `weapon` | `expended_to_pool` | Declare during an active Movement, Search, or Mission phase item-response window against any detected enemy operative on the same planet; returns to the pool after use. If it disables the sole enemy combatant, you choose Capture or Eliminate. |
| `pos_thermal_lance` | Thermal Lance | `weapon` | `repairable` | +3 Combat with a 1-in-6 breakdown check after combat (returns to the pool on breakdown). |
| `pos_disruptor_rifle` | Disruptor Rifle | `weapon` | `repairable` | +2 Firefight Combat and +1 Extract Detainees (F) bonus draw (breaks on 6 and returns to the pool). |
| `pos_orbital_relay_slate` | Orbital Relay Slate | `object` / `companion` | `repairable` | When searched, reveals enemy military units on the planet for the turn (breaks on 6 and returns to the pool). |
| `pos_hushfield_emitter` | Hushfield Emitter | `object` | `repairable` | Flat +4 Hiding even when multiple searchers sweep you (breaks on 3–6 and returns to the pool). |
| `pos_pdb_spoof_beacon` | PDB Spoof Beacon | `object` | `reusable` | Permanent: shifts opponent effective Defense Base level down by 1 during detection (Level 0 Up becomes Down), and grants +2 Hiding against military searches (no effect against operative searches). |
| `pos_forged_transit_charter` | Forged Transit Charter | `object` | `expended_to_pool` | +2 Hiding against one enemy search; returns to the pool after use. |
| `pos_cipher_key_matrix` | Cipher Key Matrix | `object` | `reusable` | Permanent +1 Hiding against enemy searches, and +1 bonus draw on Field Reconnaissance (I) and Targeted Elimination (A). |
| `pos_med_nanokit` | Med-Nanokit | `object` | `repairable` | Heals all wounds in the owner's stack at the start of your turn (breaks on 6 and returns to the pool). |
| `pos_field_rig_toolkit` | Field Rig Toolkit | `object` | `reusable` | Permanent +1 bonus draw on Cell Sabotage (S) missions. |
| `pos_chameleon_cloak` | Chameleon Cloak | `object` | `reusable` | Permanent +1 Hiding against enemy searches in any environ. |
| `pos_holo_signet` | Holo-Signet | `object` | `reusable` | Permanent +1 Diplomacy on Charter Diplomacy (D) missions — ideal on Talia Voss. |
| `pos_flash_charge` | Flash-Screen Emitter | `object` | `reusable` | Permanent −1 wound per combat round for the owner's force, applied before Firefight 2× doubling. |
| `pos_archive_decryptor` | Archive Decryptor | `object` | `repairable` | Ignores the first creature or sentry drone event against the team (breaks on 6 and returns to the pool). |
| `pos_kestrel_hound` | Kestrel Hound | `companion` | `reusable` | +1 Combat in operative encounters. Uses one transport passenger seat; adds no hiding penalty. |
| `pos_clockwork_courier` | Clockwork Courier | `companion` | `repairable` | +1 bonus draw on Field Reconnaissance (I) and Charter Diplomacy (D) (breaks on 6 and returns to the pool). Uses a transport passenger seat; adds no hiding penalty. |
| `pos_velari_wayfinder_drone` | Velari Wayfinder Drone | `companion` | `reusable` | Permanent +1 bonus draw on Field Reconnaissance (I). Uses a transport passenger seat; does not increase hiding group size. |
| `pos_syrani_scribe_automaton` | Syrani Scribe Automaton | `companion` | `repairable` | +1 Diplomacy on Charter Diplomacy (D) missions (breaks on 6 and returns to the pool). Uses a passenger seat; no hiding penalty. |
| `pos_pelagic_scout_probe` | Pelagic Scout Probe | `companion` | `repairable` | +2 Hiding against enemy searches in any environ (breaks on 6 and returns to the pool). Uses a transport passenger seat; adds no hiding penalty. |

### 7.2 Transports

| ID | Name | Role | Maneuver | Passengers | Shields | Offense | Owner / Exclusive Pilot | Pool |
|---|---|---|---|---|---|---|---|---|
| `trp_glass_wren` | Glass Wren | `insurgent` | 4 | 6 | 1 | 1 | Owner: `op_talia_voss` | No |
| `trp_cinder_dart` | Cinder Dart | `insurgent` | 5 | 4 | 1 | 2 | Owner: `op_bren_kalloway` | No |
| `trp_salt_needle` | Salt Needle | `insurgent` | 3 | 6 | 2 | 1 | Owner: `op_mira_solen` | No |
| `trp_velar_kite` | Velar Kite | `insurgent` | 4 | 5 | 2 | 1 | Owner: `op_corin_hale` | No |
| `trp_dir_courier_alpha` | Directorate Courier Alpha | `hegemony` | 4 | 4 | 2 | 2 | Excl.: `cmd_marcus_halden` | No |
| `trp_dir_inquisitor_yacht` | Inquisitor's Yacht | `hegemony` | 3 | 5 | 3 | 2 | Excl.: `cmd_veronica_kess` | No |
| `trp_dir_pool_cutter` | Directorate Pool Cutter | `hegemony` | 3 | 4 | 2 | 1 | Owner: `cmd_helena_drake` | Yes |
| `trp_dir_pool_shuttle` | Directorate Pool Shuttle | `hegemony` | 2 | 6 | 1 | 1 | — | Yes |

---

## 8. Local Populace Profiles (3) & Encounters (3)

### 8.1 Local Populace Profiles

| ID | Name | Combat | Endurance | Mode | Environ Types |
|---|---|---|---|---|---|
| `pop_free_stevedores` | Free Stevedores | 4 | 2 | `firefight` | urban, subterranean |
| `pop_canopy_foragers` | Canopy Foragers | 5 | 3 | `hand_to_hand` | urban, wild, fire |
| `pop_pelagic_divers` | Pelagic Divers | 4 | 4 | `hand_to_hand` | liquid, wild, air |

### 8.2 Unique Creature & Auto-Sentry Fallbacks

| ID | Name | Combat | Endurance | Mode | Notes |
|---|---|---|---|---|---|
| `cr_thornmaw_matriarch` | Thornmaw Matriarch | 6 | 4 | `hand_to_hand` | +2 surprise; once per game; breakOff: `not_first_round` |
| `pop_sentry_single` | Single Auto-Sentry | 4 | 2 | `hand_to_hand` | fallback #1; breakOff: `normal` |
| `pop_sentry_pair` | Paired Patrol Drones | 7 | 4 | `hand_to_hand` | fallback #2; breakOff: `normal` |

---

## 9. Star System Mission Catalog (19 Definitions)

| ID | Code | Role | Name | Letters |
|---|---|---|---|---|
| `mis_fp_sabotage_insurgent` | `S` | `insurgent` | Cell Sabotage | 1–2 |
| `mis_fp_sabotage_hegemony` | `S` | `hegemony` | Directorate Strike | 1–2 |
| `mis_fp_diplomacy_insurgent` | `D` | `insurgent` | Charter Diplomacy | 1–2 |
| `mis_fp_diplomacy_hegemony` | `D` | `hegemony` | Directorate Envoy | 1–2 |
| `mis_fp_ignite_uprising` | `R` | `insurgent` | Ignite Uprising | 1 |
| `mis_fp_pacify_uprising` | `R` | `hegemony` | Pacify Uprising | 2 |
| `mis_fp_coup_insurgent` | `C` | `insurgent` | Civic Coup | 1–4 |
| `mis_fp_coup_hegemony` | `C` | `hegemony` | Regime Purge | 1–4 |
| `mis_fp_recon_insurgent` | `I` | `insurgent` | Field Reconnaissance | 1–2 |
| `mis_fp_recon_hegemony` | `I` | `hegemony` | ISD Surveillance | 1–2 |
| `mis_fp_extract_insurgent` | `F` | `insurgent` | Extract Detainees | 1–4 |
| `mis_fp_extract_hegemony` | `F` | `hegemony` | Recover Officers | 1–4 |
| `mis_fp_elimination_insurgent` | `A` | `insurgent` | Targeted Elimination | 1 |
| `mis_fp_elimination_hegemony` | `A` | `hegemony` | Sanction Target | 1 |
| `mis_fp_establish_safehouse` | `B` | `insurgent` | Establish Safehouse | 1 |
| `mis_fp_turn_garrison` | `T` | `insurgent` | Turn Garrison | 1–2 |
| `mis_fp_recruit_insurgent` | `G` | `insurgent` | Recruit Compact Cell | 1 |
| `mis_fp_recruit_hegemony` | `G` | `hegemony` | Commission Officer | 1 |
| `mis_fp_acquire_contraband` | `P` | `insurgent` | Acquire Contraband | 1 |
