# Lore Bible — Freehold Protocol

> **Canonical Source of Truth:** Every name, faction, star system, planet, environ, operative, commander, sovereign, unit, possession, transport, creature, and prose convention in this document is **100% original** and serves as the naming, lore, and Tier 1–3 catalog overview for *Freehold Protocol*; authoritative entity schemas and all 71 environ definitions live in `data/`. See [CLEAN_ROOM_AND_LEGAL.md](CLEAN_ROOM_AND_LEGAL.md) before adding or modifying entries.

---

## 1. Tone, Visual Identity & Naming Conventions

### 1.1 Setting Pillars
- **Asymmetric Frontier Insurgency:** Small, resourceful cells of diplomats, scouts, smugglers, and defectors operating across vast, perilous star lanes against an entrenched, bureaucratic interstellar regime.
- **Political & Personal Stakes:** Wars are decided as much by whispered treaties, covert intelligence, sabotage, and popular uprisings as by orbital fleet engagements.
- **Retro-Tactile Clarity:** Crisp star charts, unmistakable faction silhouettes, high-contrast map tokens, and terse, high-impact briefing text.

### 1.2 Visual Identity & Palette Tokens

| Token Group | Role / Context | Hex Token | Visual Motif & Usage |
|---|---|---|---|
| **Freehold Amber** | `insurgent` primary | `#D9822B` | Crest (`crest_freehold_compact`): open-ring compass star bisected by a broken meridian line |
| **Signal Gold** | `insurgent` highlight | `#F2B94B` | Active cell markers, uprising banners, operative trim |
| **Deep Slate** | `insurgent` dark surface | `#1B2430` | Briefing cards, stealth indicators |
| **Ash Off-White** | `insurgent` legible text | `#E8E4DA` | Counter typography on dark fields |
| **Directorate Crimson** | `hegemony` primary | `#9E2A2B` | Crest (`crest_sovereign_directorate`): hexagonal plumb-line seal inside a locked orbital reticle |
| **Slate Iron** | `hegemony` armor / UI | `#2E3A46` | Garrison counters, provincial borders |
| **Cold Silver** | `hegemony` legible text | `#B8C2CC` | Fleet designations, PDB ratings |
| **Authority Brass** | `hegemony` accent | `#C29B57` | Provincial capitals, Central Seat insignia |
| **Star Chart Obsidian** | Neutral map canvas | `#0B0F14` | Deep-space backdrop |
| **Jump-Lane Cyan** | Hyperjump routes | `#3FA7D6` | Standard inter-system corridors |
| **Hazard Violet** | Drift / hazard routes | `#7A4E9D` | High-hazard corridors, deep-drift warnings |
| **Unrest Amber** | Political track | `#E09F3E` | Unrest threshold markers |
| **Rebellion Scarlet** | Political state | `#D64045` | Active rebellion and uprising alerts |

> **UI Contrast Reconciliation:** Per [UI_UX_SPEC.md](UI_UX_SPEC.md) §7.1, `#D9822B` (Freehold Amber) and `#9E2A2B` (Directorate Crimson) remain canonical solid crest/badge fills (`6.57:1` / `6.60:1` with badge text), while dark-surface chip strokes and text pair with Survey-Plate high-contrast tokens (`#F0A43A` Freehold Amber Stroke for `insurgent`, `#74B4FF` Directorate Sky Stroke for `hegemony`, `#B78FE0` Hazard Lavender Stroke for drift lanes, and `#F16A6F` Rebellion Coral superseding `#D64045` on dark surfaces).

### 1.3 Naming & Canonical ID Conventions
- **Canonical IDs:** Strictly lowercase ASCII `snake_case` (`^[a-z][a-z0-9_]*$`), unique across the entire campaign, with domain prefixes (`faction_`, `crest_`, `prov_`, `sys_`, `pln_`, `env_`, `terr_`, `pol_`, `op_`, `cmd_`, `sov_`, `unit_`, `pos_`, `trp_`, `cr_`, `pop_`, `sec_`, `mis_`, `scn_`, `gev_`, `sa_`, `fp_act_`, `fp_ev_`).
- **Display Names:** Short, counter-readable proper nouns (1–2 words where possible for map labels; longer titles use short counter abbreviations on tokens).
- **Strict Originality:** Zero third-party franchise titles, trademarked terms, legacy dynastic-regime clichés, or thinly disguised homages. Refer to the factions exclusively as **The Freehold Compact** (`insurgent`) and **The Sovereign Directorate** (`hegemony`).

---

## 2. Core Factions & Terminology Dictionary

### 2.1 The Freehold Compact (`faction_freehold_compact` — `role: "insurgent"`)
- **Identity:** A decentralized coalition of rimward charter worlds, free-port syndicates, defected naval officers, archivists, and frontier scouts bound by the clandestine **Freehold Protocol** charter.
- **Political Structure:** No fixed capital. Strategic coordination flows through a concealed **Command Cell (Hidden HQ)** that rotates between sympathetic frontier environs whenever Directorate sweep nets close in.
- **Military Doctrine:** Asymmetric denial, surgical sabotage, diplomatic cascades across star-faring polities, blockade-running, and localized popular uprisings backed by mobile raider wings.
- **Galactic Resource Cap:** `199` (exempt from elite unit and Level 2 Defense Base upkeep; stored reserves are wiped if the Command Cell (Hidden HQ) is destroyed).

### 2.2 The Sovereign Directorate (`faction_sovereign_directorate` — `role: "hegemony"`)
- **Identity:** An entrenched core-world administrative autocracy that imposes interstellar order through Provincial Governors, the Directorate Navy, Planetary Defense Bases (PDBs), and the Internal Security Directorate (ISD).
- **Political Structure:** Governed from the **Central Government Seat** on **Aurelia Prime** (`pln_aurelia_prime`) in the **Core Meridian** (`prov_core_meridian`), with tax collection and fleet staging delegated to four Provincial Capitals.
- **Military Doctrine:** Orbital supremacy, multi-tiered defense bases, sector-wide search sweeps, counter-insurgency hunter teams, and—under Tier 3 Atrocity Protocols—exemplary devastation of rebellious environs or worlds.
- **Galactic Resource Cap:** `99` (subject to scheduled single-province taxation and compulsory maintenance before discretionary purchases).

### 2.3 Terminology Dictionary

| Term | Canonical Meaning |
|---|---|
| **Command Cell (Hidden HQ)** | The Freehold Compact's secret strategic headquarters; disabled in Tier 1, relocatable in Tier 2–3 (`relocatable_extension`) or fixed in classic Tier 3 (`fixed_baseline`). |
| **PDB (Planetary Defense Base)** | Orbital-surface defense network (`level 0..2`, posture `up` or `down`) governing orbital detection, raking fire, and surface control. |
| **Hyperjump Corridor** | Charted inter-system transit lane defined by `jumpDistance` and `hazardModifier`; failed navigation induces `minor_drift` or `deep_drift`. |
| **Star-Faring Polity** | An interstellar cultural or guild diaspora linked to a canonical homeworld (`populationHomeworlds`) capable of propagating diplomatic or rebellion domino shifts. |
| **Regional Sovereign** | A neutral or dormant local ruler (`characterClass: "sovereign"`) whose alignment and local levies can be summoned once regional thresholds are met. |
| **HQ Sweep** | A public-legality Directorate search declared during Opposing Search in `relocatable_extension` to locate an unrevealed Command Cell. |
| **Strategic Assignment** | A Tier 3 Directorate operational directive authorizing free fleet movement between two named provinces while restricting outside deployments. |
| **Atrocity Protocol** | An event-triggered Tier 3 Directorate escalation permitting environ devastation or irreversible planetary destruction at severe political backlash cost. |

---

## 3. Six Terrain Specializations

The six setting terrain labels below are lore archetypes mapped to `starcell-engine`'s six mechanical `environType` values (`urban`, `wild`, `subterranean`, `liquid`, `air`, `fire`) and three action-resolution categories (`urban` | `wild` | `special`). Campaign JSON declares `environType` and `actionSection` directly (no separate setting terrain ID field); `environType` governs mechanical terrain rules.

| Terrain ID | Display Name | Mechanical `environType` | Action Category | Setting Description |
|---|---|---|---|---|
| `terr_arcology` | Arcology Sprawl | `urban` | `urban` | Dense stacked civic towers, transit concourses, and crowded market decks. |
| `terr_foundry` | Industrial Foundry | `urban` | `urban` | Orbital-fed refineries, cargo drydocks, reactor yards, and heavy assembly rings. |
| `terr_badlands` | Cinder Badlands | `fire` | `special` | Dust-scoured canyons, basalt flats, and geothermal rifts with sparse shelter. |
| `terr_canopy` | Deep Canopy | `wild` | `wild` | Bioluminescent jungle tiers, fungal wetlands, and tangled highland hollows. |
| `terr_submerged` | Abyssal Trench | `liquid` | `special` | Pressure-sealed benthic rigs, pelagic domes, and dark oceanic canyons. |
| `terr_citadel` | Highland Citadel | `subterranean` or `air` | `special` | Fortified alpine vaults, sky-tether anchors, and ancient archive spires. |

---

## 4. Galaxy & Scenario Geography

### 4.1 Star-Faring Polities (`populationHomeworlds`)

| Polity ID | Display Name | Canonical Homeworld(s) | Cultural & Political Profile |
|---|---|---|---|
| `pol_velari` | Velari Navigators | `pln_velar_prime` (`sys_velar_crossing`) | Chart-keepers and jump-lane pilots fiercely protective of free transit rights. |
| `pol_korran` | Korran Guilds | `pln_korra_forge` (`sys_korra_belt`) | Foundry artisans and ore-hauling syndicates resentful of Directorate excise levies. |
| `pol_syrani` | Syrani Archivists | `pln_syra_spire` (`sys_syra_reach`) | Data-monks and diplomatic mediators guarding pre-Directorate planetary records. |
| `pol_tethyan` | Tethyan Mariners | `pln_tethys_deep` (`sys_tethys`) | Deep-ocean riggers and hydro-harvesters skilled in submerged logistics. |

---

### 4.2 Tier 1 Star System Operations — `sys_kestrel_reach` (`star_system`, Tier 1, `hqMode` disabled)

- **Playable Presets:** `scn_first_spark` (*First Spark*, early uprising, PDBs 1/0/0 Up, 6 VP), `scn_kestrel_flashpoint` (*Kestrel Flashpoint*, late uprising with Verdigris under Compact control, PDBs 2/1/0 Up, 17 VP), plus Hard / Very Hard Classic-Format Challenge presets `scn_first_spark_classic` (PDBs 2/1/0 Up, 12 VP) and `scn_kestrel_flashpoint_classic` (PDBs 2/1/1 Up, 20 VP).
- **Lore Sector Background (Non-Active in Tier 1):** Located within the **Kestrel Marches**, a 5-system border sector on the inner edge of `prov_rim_corridor` comprising `sys_kestrel_reach` (active in Tier 1) and four background neighbor systems (`sys_cinder_ford`, `sys_brine_gate`, `sys_talon_drift`, `sys_marrow_bend`) that become playable in Tier 2.
- **Active Geography:** Exactly **1 active star system (`sys_kestrel_reach`)** with **3 active planets**, 9 environs (covering all 6 terrain specializations and all 3 action-resolution categories `urban` | `wild` | `special`), initial PDB postures, loyalty presets, populace profiles, unique fauna, and sentry fallbacks.

#### Active System: `sys_kestrel_reach` — Kestrel Reach

| Planet ID | Display Name | Initial PDB (First Spark) | Loyalty (Min/Max/Init) | Political State / Controller | Star-Faring Polities | Local Populace |
|---|---|---|---|---|---|---|
| `pln_kestrel_prime` | Kestrel Prime | Level 1 `up` | `-2 / +2 / 0` | `hegemony_state` / `hegemony` | `pol_velari`, `pol_korran` | `pop_free_stevedores` |
| `pln_verdigris` | Verdigris | Level 0 `up` | `-2 / +2 / -1` | `hegemony_state` / `hegemony` | `pol_korran` | `pop_canopy_foragers` |
| `pln_thalassa_iv` | Thalassa IV | Level 0 `up` | `-2 / +2 / +1` | `hegemony_state` / `hegemony` | `pol_tethyan` | `pop_pelagic_divers` |

#### Active Environs in `sys_kestrel_reach`

| Environ ID | Planet | Display Name | Terrain (`Category`) | Size | Hiding Cap | Unique Creature / Notes |
|---|---|---|---|---|---|---|
| `env_kestrel_spire` | `pln_kestrel_prime` | Kestrel Spire | `terr_arcology` (`urban`) | 3 | 4 | Civic governor's quarter and transit hub |
| `env_kestrel_yard` | `pln_kestrel_prime` | Dockyard Nine | `terr_foundry` (`urban`) | 2 | 3 | Freight transfer gantry and smugglers' berths |
| `env_kestrel_vault` | `pln_kestrel_prime` | High Meridian Vault | `terr_citadel` (`special`) | 2 | 2 | Subterranean Directorate customs vault |
| `env_verdigris_dock` | `pln_verdigris` | Timberline Pad | `terr_foundry` (`urban`) | 2 | 3 | Ore-barge staging apron |
| `env_verdigris_fen` | `pln_verdigris` | Thornmaw Fen | `terr_canopy` (`wild`) | 3 | 5 | Home to unique creature `cr_thornmaw_matriarch` (`combat: 6, endurance: 4`) |
| `env_verdigris_basin` | `pln_verdigris` | Rustwater Basin | `terr_badlands` (`special`) | 2 | 4 | Abandoned strip-mine canyons (`fire` terrain, `special` deck section) |
| `env_thalassa_rig` | `pln_thalassa_iv` | Rig Pelagos | `terr_submerged` (`special`) | 3 | 3 | Deep-sea listening array and hydro-refinery |
| `env_thalassa_reef` | `pln_thalassa_iv` | Glasskelp Atoll | `terr_canopy` (`wild`) | 2 | 4 | Floating kelp-barrens and tidal caverns |
| `env_thalassa_citadel` | `pln_thalassa_iv` | Watchtower Crag | `terr_citadel` (`special`) | 2 | 2 | Sea-stack garrison beacon (`air` terrain) |

#### Unique Fauna, Local Populace & Sentry Fallback Profiles

| Profile ID | Type | Display Name | Combat | Endurance | Terrain / Environ Affinity & Notes |
|---|---|---|---|---|---|
| `cr_thornmaw_matriarch` | Unique Creature | Thornmaw Matriarch | `6` | `4` | `env_verdigris_fen` (`terr_canopy` / `wild`); `oncePerGame: true`; apex ambush predator of Verdigris (appears at most once per game even if it survives) |
| `cr_cinder_wyrm` | Unique Creature | Cinder Wyrm | `5` | `5` | `terr_badlands` (`special`); `oncePerGame: true`; Tier 2–3 geothermal burrower |
| `cr_abyssal_leviathan` | Unique Creature | Abyssal Leviathan | `7` | `4` | `terr_submerged` (`special`); `oncePerGame: true`; Tier 2–3 benthic terror |
| `pop_sentry_single` | Sentry Fallback | Single Auto-Sentry (`1`-drone) | `4` | `2` | `hand_to_hand`; `woundsReduceStrength: true`; fallback in environs lacking a unique creature on opponent-controlled worlds |
| `pop_sentry_pair` | Sentry Fallback | Paired Patrol Drones (`2`-drone) | `7` | `4` | `hand_to_hand`; `woundsReduceStrength: true`; escalated fallback in environs lacking a unique creature on opponent-controlled worlds |
| `pop_free_stevedores` | Local Populace | Free Stevedores | `4` | `2` | `firefight`; `urban` / `subterranean` (Kestrel Prime) |
| `pop_canopy_foragers` | Local Populace | Canopy Foragers | `5` | `3` | `hand_to_hand`; `urban` / `wild` / `fire` (Verdigris) |
| `pop_pelagic_divers` | Local Populace | Pelagic Divers | `4` | `4` | `hand_to_hand`; `liquid` / `wild` / `air` (Thalassa IV) |
| `pop_foundry_unions` | Local Populace | Foundry Unions | `3` | `3` | `firefight`; `urban` / `fire`; militant labor collectives (Tier 2–3) |
| `pop_nomad_clans` | Local Populace | Cinder Nomads | `4` | `2` | `hand_to_hand`; `fire` / `wild`; mobile desert scouts (Tier 2–3) |
| `pop_archive_wardens` | Local Populace | Archive Wardens | `3` | `4` | `firefight`; `subterranean` / `air`; defensive monastic custodians (Tier 2–3) |

---

### 4.3 Scenario 2 — "Rim Corridor" (`province`, Tier 2, `hqMode: "relocatable_extension"`)

- **Active Province:** `prov_rim_corridor` — **Rim Corridor** (12 star systems, including Scenario 1's `sys_kestrel_reach` and its 4 Kestrel Marches neighbors).
- **Provincial Capital:** `pln_vanguard_station` in `sys_vanguard_gate` (`hqForbidden: true`).
- **Star-Faring Homeworlds in Province:** `pln_velar_prime` (`pol_velari` in `sys_velar_crossing`) and `pln_korra_forge` (`pol_korran` in `sys_korra_belt`).
- **Regional Sovereigns in Province:** `sov_archon_verek` (`pln_sable_citadel`) and `sov_matriarch_sela` (`pln_lumen_prime`).

| System ID | Display Name | Key Planet(s) | Coordinates `(x, y)` | Special Flags / Notes |
|---|---|---|---|---|
| `sys_kestrel_reach` | Kestrel Reach | `pln_kestrel_prime`, `pln_verdigris`, `pln_thalassa_iv` | `(12, 24)` | Scenario 1 active system (Kestrel Marches) |
| `sys_cinder_ford` | Cinder Ford | `pln_cinder_ford` | `(18, 28)` | Kestrel Marches lore neighbor; arid fuel depot |
| `sys_brine_gate` | Brine Gate | `pln_brine_gate` | `(8, 29)` | Kestrel Marches lore neighbor; oceanic relay |
| `sys_talon_drift` | Talon Drift | `pln_talon_drift` | `(15, 18)` | Kestrel Marches lore neighbor; asteroid listening post |
| `sys_marrow_bend` | Marrow Bend | `pln_marrow_bend` | `(6, 20)` | Kestrel Marches lore neighbor; wild spore-world |
| `sys_vanguard_gate` | Vanguard Gate | `pln_vanguard_station` (Provincial Capital) | `(26, 22)` | `hqForbidden: true`; Directorate regional fleet bastion |
| `sys_velar_crossing` | Velar Crossing | `pln_velar_prime` (`pol_velari` Homeworld) | `(22, 14)` | Star-faring navigator nexus (`hqForbidden: false` at system level; homeworld planet excluded from HQ by rule) |
| `sys_korra_belt` | Korra Belt | `pln_korra_forge` (`pol_korran` Homeworld) | `(30, 30)` | Foundry guild homeworld (`hqForbidden: false` at system level; homeworld planet excluded from HQ by rule) |
| `sys_ashen_shoal` | Ashen Shoal | `pln_ashen_shoal` | `(34, 18)` | Border trade lane toward `prov_iron_veil` |
| `sys_red_anchorage` | Red Anchorage | `pln_red_anchorage` | `(20, 34)` | Free-port anchorage with hidden drydocks |
| `sys_sable_watch` | Sable Watch | `pln_sable_citadel` | `(28, 10)` | Seat of Sovereign `sov_archon_verek` |
| `sys_lumen_cross` | Lumen Cross | `pln_lumen_prime` | `(10, 12)` | Seat of Sovereign `sov_matriarch_sela`; gateway to `prov_drift_expanse` |

#### Rim Corridor Inter-System Jump Routes (`spaceRoutes`)

| Origin System | Destination System | `jumpDistance` | `hazardModifier` | Route Character |
|---|---|---|---|---|
| `sys_kestrel_reach` | `sys_cinder_ford` | `1` | `0` | Maintained patrol spur |
| `sys_kestrel_reach` | `sys_brine_gate` | `1` | `0` | Rimward trade channel |
| `sys_kestrel_reach` | `sys_talon_drift` | `1` | `+1` | Debris-strewn shortcut |
| `sys_kestrel_reach` | `sys_marrow_bend` | `2` | `+1` | Uncharted spore-cloud drift |
| `sys_talon_drift` | `sys_velar_crossing` | `1` | `0` | Velari beacon highway |
| `sys_talon_drift` | `sys_vanguard_gate` | `2` | `0` | Directorate trunk corridor |
| `sys_cinder_ford` | `sys_vanguard_gate` | `1` | `0` | Garrison supply route |
| `sys_cinder_ford` | `sys_red_anchorage` | `1` | `+1` | Smuggler back-lane |
| `sys_brine_gate` | `sys_marrow_bend` | `1` | `0` | Outer picket loop |
| `sys_marrow_bend` | `sys_lumen_cross` | `2` | `+1` | Frontier approach |
| `sys_vanguard_gate` | `sys_velar_crossing` | `1` | `0` | Core-bound transit spine |
| `sys_vanguard_gate` | `sys_korra_belt` | `2` | `0` | Heavy ore-barge lane |
| `sys_vanguard_gate` | `sys_ashen_shoal` | `1` | `0` | Inter-province military gate |
| `sys_velar_crossing` | `sys_sable_watch` | `1` | `0` | Charter-house corridor |
| `sys_velar_crossing` | `sys_lumen_cross` | `2` | `0` | Long-range navigator leg |
| `sys_korra_belt` | `sys_red_anchorage` | `2` | `+1` | Unpatrolled foundry bypass |
| `sys_korra_belt` | `sys_ashen_shoal` | `2` | `0` | Forge-belt freight line |
| `sys_sable_watch` | `sys_ashen_shoal` | `2` | `+1` | High-radiation rim jump |

---

### 4.4 Scenario 3 — "Freehold Protocol" (`galactic`, Tier 3)

- **Active Geography:** Full **4-province, 32-system** galaxy incorporating `prov_rim_corridor` (12 systems) plus three additional provinces (`prov_core_meridian`, `prov_iron_veil`, `prov_drift_expanse`).
- **Provincial Summary:**

| Province ID | Display Name | Systems | Provincial Capital | Tax Slot | Adjacent Provinces |
|---|---|---|---|---|---|
| `prov_core_meridian` | Core Meridian | `8` | `pln_aurelia_prime` *(Central Seat & First Province Capital)* | `1` | `prov_rim_corridor`, `prov_iron_veil`, `prov_drift_expanse` |
| `prov_rim_corridor` | Rim Corridor | `12` | `pln_vanguard_station` | `2` | `prov_core_meridian`, `prov_iron_veil`, `prov_drift_expanse` |
| `prov_iron_veil` | Iron Veil | `6` | `pln_khorvath_forge` | `3` | `prov_core_meridian`, `prov_rim_corridor` |
| `prov_drift_expanse` | Drift Expanse | `6` | `pln_solis_haven` | `4` | `prov_core_meridian`, `prov_rim_corridor` |

#### Galactic-Plane Map Projection Contract (`map_galaxy_freehold.svg`, `viewBox="0 0 2000 1200"`)

Per [UI_UX_SPEC.md](UI_UX_SPEC.md) §9.3, all 32 Scenario 3 star systems share one unified galactic-plane `(x, y)` coordinate frame in which all 12 `prov_rim_corridor` systems preserve their §4.3 coordinates verbatim (`x ∈ [6, 34]`, `y ∈ [10, 34]`), keeping `map_prov_rim_corridor.svg`'s affine transform 100% invariant. The remaining three provinces occupy non-overlapping regions around `prov_rim_corridor`: `prov_core_meridian` to the north (`x ∈ [8, 32]`, `y ∈ [-22, 1]`), `prov_iron_veil` to the east (`x ∈ [46, 72]`, `y ∈ [-14, 26]`), and `prov_drift_expanse` to the west (`x ∈ [-32, -6]`, `y ∈ [-16, 22]`).

- **Galactic System Extents:** `x ∈ [-32, 72]` (span `104`, midpoint `20`), `y ∈ [-22, 34]` (span `56`, midpoint `6`).
- **Uniform Aspect-Preserving Affine Projection (`viewBox="0 0 2000 1200"`):**
  - `scale = 16`
  - `xOffset = 1000 - 20 * 16 = 680`
  - `yOffset = 600 - 6 * 16 = 504`
  - `px = 680 + 16 * x`, `py = 504 + 16 * y`
- **Pixel Bounds & Spacing Guarantees:** All 32 systems project into `px ∈ [168, 1832]` and `py ∈ [152, 1048]` (`>= 152px` margin on all sides, strictly inside `[100, 1900] × [100, 1100]`). All four province boundary polygons project into `px ∈ [88, 1912]` and `py ∈ [88, 1112]`. Minimum pairwise inter-system Euclidean distance is `101.19px` (`sys_cinder_ford` ↔ `sys_red_anchorage`, `>= 80px`), preventing `>= 32px` hit-target collisions.

#### Province Boundary Polygons (Galactic `(x, y)` Coordinates)

Ordered clockwise vertex arrays in the galactic `(x, y)` frame. Every star system lies strictly inside its own province polygon (`>= 2.00` galactic units / `>= 32.0px` interior edge margin), and all four polygons are simple, non-self-intersecting, and pairwise disjoint.

| Province ID | Ordered Vertex Array `[(x, y), ...]` |
|---|---|
| `prov_core_meridian` | `[(4, -26), (36, -26), (37, -14), (36, 4), (20, 6), (4, 4), (3, -14)]` |
| `prov_rim_corridor` | `[(3, 8), (37, 8), (38, 22), (34, 36), (19, 38), (5, 34), (2, 20)]` |
| `prov_iron_veil` | `[(43, -10), (65, -19), (77, 12), (56, 31), (42, 18), (41, 4)]` |
| `prov_drift_expanse` | `[(-37, -10), (-14, -21), (-2, -4), (-1, 10), (-8, 27), (-29, 20)]` |

#### Additional Provinces & Star Systems (20 Systems Beyond Rim Corridor)

*(For the 12 `prov_rim_corridor` star systems and their canonical `(x, y)` coordinates, see §4.3 above; all 12 coordinates are carried into Scenario 3 verbatim.)*

| Province | System ID | Display Name | Primary Planet | Coordinates `(x, y)` | Special Role |
|---|---|---|---|---|---|
| `prov_core_meridian` | `sys_aurelia` | Aurelia | `pln_aurelia_prime` | `(20, -11)` | Central Government Seat & First Province Capital (`hqForbidden: true`) |
| `prov_core_meridian` | `sys_meridian_arch` | Meridian Arch | `pln_meridian_arch` | `(32, -13)` | Naval Admiralty drydocks (`hqForbidden: true`) |
| `prov_core_meridian` | `sys_valen_court` | Valen Court | `pln_valen_court` | `(9, -13)` | Seat of Sovereign `sov_chancellor_orla` |
| `prov_core_meridian` | `sys_halcyon_ring` | Halcyon Ring | `pln_halcyon_ring` | `(8, -2)` | Core diplomatic enclave |
| `prov_core_meridian` | `sys_censor_gate` | Censor Gate | `pln_censor_gate` | `(13, -22)` | ISD interrogation prison world (`hqForbidden: true`) |
| `prov_core_meridian` | `sys_palladium` | Palladium | `pln_palladium` | `(26, -22)` | Treasury vault world |
| `prov_core_meridian` | `sys_vectis` | Vectis | `pln_vectis` | `(20, 1)` | Core-to-Rim junction hub |
| `prov_core_meridian` | `sys_calder_bank` | Calder Bank | `pln_calder_bank` | `(31, -2)` | Commercial clearinghouse |
| `prov_iron_veil` | `sys_khorvath` | Khorvath | `pln_khorvath_forge` | `(60, 4)` | Provincial Capital (`hqForbidden: true`) |
| `prov_iron_veil` | `sys_tethys` | Tethys | `pln_tethys_deep` | `(54, 26)` | `pol_tethyan` Star-Faring Homeworld |
| `prov_iron_veil` | `sys_slag_crown` | Slag Crown | `pln_slag_crown` | `(64, -14)` | Heavy armor-plate foundries |
| `prov_iron_veil` | `sys_ferrum_deep` | Ferrum Deep | `pln_ferrum_deep` | `(72, 12)` | Seat of Sovereign `sov_warden_torv` |
| `prov_iron_veil` | `sys_anvil_pass` | Anvil Pass | `pln_anvil_pass` | `(46, 12)` | Strategic choke-point fortress |
| `prov_iron_veil` | `sys_bellows_arc` | Bellows Arc | `pln_bellows_arc` | `(48, -4)` | Seat of Sovereign `sov_guildmaster_tarik` |
| `prov_drift_expanse` | `sys_solis` | Solis | `pln_solis_haven` | `(-18, -2)` | Provincial Capital (`hqForbidden: true`) |
| `prov_drift_expanse` | `sys_syra_reach` | Syra Reach | `pln_syra_spire` | `(-6, 4)` | `pol_syrani` Star-Faring Homeworld |
| `prov_drift_expanse` | `sys_shatter_belt` | Shatter Belt | `pln_shatter_belt` | `(-10, 22)` | Smuggler refit archipelago |
| `prov_drift_expanse` | `sys_quiet_well` | Quiet Well | `pln_quiet_well` | `(-14, -16)` | Seat of Sovereign `sov_oracle_nyx` |
| `prov_drift_expanse` | `sys_ember_wake` | Ember Wake | `pln_ember_wake` | `(-26, 14)` | Volatile geothermal frontier |
| `prov_drift_expanse` | `sys_far_cairn` | Far Cairn | `pln_far_cairn` | `(-32, -8)` | Remote precursor monument world |

#### Intra-Province Jump Routes Beyond Rim Corridor (`spaceRoutes`)

*(The 18 internal `prov_rim_corridor` jump routes in §4.3 remain intact and combine with the 28 intra-province routes below plus the 10 inter-province routes for 56 total galactic corridors.)*

| Province | Origin System | Destination System | `jumpDistance` | `hazardModifier` | Route Character |
|---|---|---|---|---|---|
| `prov_core_meridian` | `sys_aurelia` | `sys_vectis` | `1` | `0` | Central-to-Rim trunk spine |
| `prov_core_meridian` | `sys_aurelia` | `sys_meridian_arch` | `1` | `0` | Admiralty dispatch corridor |
| `prov_core_meridian` | `sys_aurelia` | `sys_valen_court` | `1` | `0` | Chancellery transit lane |
| `prov_core_meridian` | `sys_aurelia` | `sys_palladium` | `1` | `0` | Treasury bullion escort route |
| `prov_core_meridian` | `sys_aurelia` | `sys_censor_gate` | `1` | `0` | ISD prisoner transfer lane |
| `prov_core_meridian` | `sys_vectis` | `sys_halcyon_ring` | `1` | `0` | Western Core diplomatic loop |
| `prov_core_meridian` | `sys_vectis` | `sys_calder_bank` | `1` | `0` | Eastern Core clearinghouse lane |
| `prov_core_meridian` | `sys_halcyon_ring` | `sys_valen_court` | `1` | `0` | Aristocratic charter corridor |
| `prov_core_meridian` | `sys_calder_bank` | `sys_meridian_arch` | `1` | `0` | Naval supply artery |
| `prov_core_meridian` | `sys_valen_court` | `sys_censor_gate` | `2` | `0` | Northern patrol ring |
| `prov_core_meridian` | `sys_meridian_arch` | `sys_palladium` | `2` | `0` | Armored reserve corridor |
| `prov_core_meridian` | `sys_censor_gate` | `sys_palladium` | `2` | `+1` | High-security outer Core perimeter |
| `prov_iron_veil` | `sys_khorvath` | `sys_anvil_pass` | `1` | `0` | Fortress supply trunk |
| `prov_iron_veil` | `sys_khorvath` | `sys_bellows_arc` | `1` | `0` | Smelter guild highway |
| `prov_iron_veil` | `sys_khorvath` | `sys_slag_crown` | `1` | `+1` | Heavy foundry ore lane |
| `prov_iron_veil` | `sys_khorvath` | `sys_ferrum_deep` | `1` | `0` | Deep-mine garrison spur |
| `prov_iron_veil` | `sys_khorvath` | `sys_tethys` | `2` | `0` | Hydro-coolant freight corridor |
| `prov_iron_veil` | `sys_anvil_pass` | `sys_bellows_arc` | `1` | `0` | Western Veil picket line |
| `prov_iron_veil` | `sys_anvil_pass` | `sys_tethys` | `2` | `+1` | Southern Veil patrol route |
| `prov_iron_veil` | `sys_slag_crown` | `sys_ferrum_deep` | `2` | `+1` | Slag-field outer bypass |
| `prov_drift_expanse` | `sys_solis` | `sys_syra_reach` | `1` | `0` | Provincial capital courier lane |
| `prov_drift_expanse` | `sys_solis` | `sys_quiet_well` | `1` | `+1` | Syrani archive approach |
| `prov_drift_expanse` | `sys_solis` | `sys_ember_wake` | `2` | `+1` | Geothermal frontier spur |
| `prov_drift_expanse` | `sys_solis` | `sys_far_cairn` | `2` | `+2` | Deep-drift monument run |
| `prov_drift_expanse` | `sys_syra_reach` | `sys_shatter_belt` | `2` | `+1` | Archipelago smuggler track |
| `prov_drift_expanse` | `sys_shatter_belt` | `sys_ember_wake` | `2` | `+1` | Unpatrolled rimward rift |
| `prov_drift_expanse` | `sys_quiet_well` | `sys_far_cairn` | `2` | `+2` | Precursor nebula drift |
| `prov_drift_expanse` | `sys_ember_wake` | `sys_far_cairn` | `2` | `+2` | Outer Expanse hazard loop |

#### Inter-Province Jump Routes (`spaceRoutes`)

Matches the Provincial Summary adjacency graph 1:1 across all 5 adjacent province pairs. By design, there is **no direct jump corridor** between `prov_iron_veil` and `prov_drift_expanse`; transit between them passes through `prov_core_meridian` or `prov_rim_corridor`.

| Province Pair | Origin System | Destination System | `jumpDistance` | `hazardModifier` | Route Character |
|---|---|---|---|---|---|
| `prov_core_meridian` ↔ `prov_rim_corridor` | `sys_vectis` | `sys_velar_crossing` | `1` | `0` | Primary Core-to-Rim transit spine |
| `prov_core_meridian` ↔ `prov_rim_corridor` | `sys_calder_bank` | `sys_sable_watch` | `2` | `0` | Eastern charter customs lane |
| `prov_core_meridian` ↔ `prov_iron_veil` | `sys_calder_bank` | `sys_bellows_arc` | `2` | `0` | Core-Veil industrial excise trunk |
| `prov_core_meridian` ↔ `prov_iron_veil` | `sys_meridian_arch` | `sys_slag_crown` | `2` | `+1` | Admiralty armor-plate corridor |
| `prov_core_meridian` ↔ `prov_drift_expanse` | `sys_halcyon_ring` | `sys_syra_reach` | `2` | `0` | Diplomatic archive corridor |
| `prov_core_meridian` ↔ `prov_drift_expanse` | `sys_valen_court` | `sys_quiet_well` | `2` | `+1` | High-latitude courier rift |
| `prov_rim_corridor` ↔ `prov_iron_veil` | `sys_ashen_shoal` | `sys_anvil_pass` | `1` | `0` | Border trade lane & fortified gate |
| `prov_rim_corridor` ↔ `prov_iron_veil` | `sys_korra_belt` | `sys_tethys` | `2` | `+1` | Korran-Tethyan guild bypass |
| `prov_rim_corridor` ↔ `prov_drift_expanse` | `sys_lumen_cross` | `sys_syra_reach` | `2` | `0` | Lumen Cross gateway corridor |
| `prov_rim_corridor` ↔ `prov_drift_expanse` | `sys_marrow_bend` | `sys_shatter_belt` | `2` | `+2` | Smuggler deep-drift crossing |

#### 10 Planetary Secret Archetypes (Tier 3 `data/events/`)

| Secret ID | Display Name | `secretType` | `removableByArchive` | `rebellionResourceExempt` | Narrative & Mechanical Hook |
|---|---|---|---|---|---|
| `sec_dormant_minefield` | Dormant Minefield | `trap` | `true` | `false` | Pre-war orbital-surface snares wounding unwarned searchers |
| `sec_isd_listening_trap` | ISD Listening Trap | `trap` | `true` | `false` | Triggers at Insurgent Opposing Search start, exposing phasing operatives in the environ |
| `sec_smuggler_armory` | Smuggler Armory | `cache` | `false` | `false` | Concealed weapon and possession cache for the discoverer |
| `sec_precursor_fuel_vault` | Precursor Fuel Vault | `cache` | `false` | `false` | Grants +1 extra mission bonus draw in the environ |
| `sec_mariner_covenant` | Mariner Covenant | `native_ally` | `false` | `false` | Triggers a popular surge |
| `sec_canopy_wardens` | Canopy Wardens | `native_ally` | `false` | `false` | Blocks enemy searches in the environ |
| `sec_syrani_cipher_vault` | Syrani Cipher Vault | `archive_intel` | `false` | `false` | Encrypted Directorate transit ledger yielding +2 Compact resources |
| `sec_directorate_black_file` | Directorate Black File | `archive_intel` | `false` | `false` | Compromised governor dossiers shifting loyalty toward unrest |
| `sec_spore_bloom_hazard` | Spore Bloom Hazard | `hazard` | `false` | `true` | Blocks mission bonus draws in the environ |
| `sec_beacon_sanctuary` | Beacon Sanctuary | `special_site` | `false` | `true` | Heals all wounded operatives in the discoverer's stack |

---

## 5. Complete Canonical Rosters

### 5.1 Freehold Compact Operatives (`insurgent` — 20 Canonical Operatives)

*Template `startsInReserve` is `false` for every Compact operative except the four Tier 3 reserves (`op_garrett_voss`, `op_selene_teth`, `op_riven_cairn`, `op_ines_valen`), which are `true`; scenario files (`reserveOperativeIds`) govern which operatives start in reserve per operation. Scenario Tier availability: `S1` = Tier 1–3 (7 operatives), `S2` = Tier 2–3 (+6 operatives), `S3` = Tier 3 (+7 operatives).*

| Operative ID | Display Name | Tier | Primary Specialty | Key Trait Identity | Homeworld(s) | Assigned / Signature Transport | Starts in Reserve |
|---|---|---|---|---|---|---|---|
| `op_talia_voss` | Talia Voss | `S1` | Diplomacy / Leadership | Charter Envoy | `pln_kestrel_prime` | `trp_glass_wren` *(assigned)* | `false` |
| `op_bren_kalloway` | Bren Kalloway | `S1` | Intelligence / Sabotage | Signal Intuition | `pln_verdigris` | `trp_cinder_dart` *(assigned)* | `false` |
| `op_mira_solen` | Mira Solen | `S1` | Combat / Ground Leader | Iron Resolve | `pln_thalassa_iv` | `trp_salt_needle` *(signature)* | `false` |
| `op_corin_hale` | Corin Hale | `S1` | Navigation / Piloting | Slipstream Pilot | `pln_kestrel_prime` | `trp_velar_kite` *(assigned)* | `false` |
| `op_vesper_lin` | Vesper Tarn | `S1` | Stealth / Intelligence | Ghost Step | `pln_kestrel_prime` | — | `false` |
| `op_dax_morr` | Dax Morr | `S1` | Combat / Extraction | Jailbreak Specialist | `pln_verdigris` | — | `false` |
| `op_sera_kade` | Sera Kade | `S1` | Medical / Diplomacy | Field Triage (turn-start stack heal) | `pln_thalassa_iv` | — | `false` |
| `op_joren_vel` | Joren Vel | `S2` | Space Leadership / Nav | Naval blockade-runner & fleet tactician | `pln_velar_prime` | `trp_amber_lark` *(signature)* | `false` |
| `op_nyla_korr` | Nyla Korr | `S2` | Repair / Sabotage | Foundry Rigger (Sabotage & Excise Raid specialist) | `pln_korra_forge` | `trp_iron_sparrow` *(signature)* | `false` |
| `op_kael_dorn` | Kael Dorn | `S2` | Ground Leadership / Combat | Uprising organizer & shock captain | `pln_cinder_ford` | — | `false` |
| `op_orla_venn` | Orla Venn | `S2` | Intelligence / Stealth | Counter-sweep decoy specialist | `pln_red_anchorage` | `trp_ghost_skiff` *(assigned)* | `false` |
| `op_torin_ash` | Torin Ash | `S2` | Diplomacy / Royalty | Royal affiliation (`sov_archon_verek`) | `pln_sable_citadel` | — | `false` |
| `op_lyra_chen` | Lyra Chen | `S2` | Intelligence / Comms | Archive Cipher (Field Reconnaissance & Charter Expedition specialist) | `pln_lumen_prime` | — | `false` |
| `op_soren_krell` | Soren Krell | `S3` | Space Leadership | Defector Commodore (Military Combat tactician) | `pln_aurelia_prime` | `trp_drifter_crow` *(assigned)* | `false` |
| `op_amara_syra` | Amara Syra | `S3` | Diplomacy / Archive | Syrani Mediator (Diplomacy specialist) | `pln_syra_spire` | — | `false` |
| `op_garrett_voss` | Garrett Voss | `S3` | Combat / Targeted Elimination | High-risk strike operative | `pln_khorvath_forge` | — | `true` |
| `op_selene_teth` | Selene Teth | `S3` | Navigation / Special | Submerged-environ & pelagic specialist | `pln_tethys_deep` | — | `true` |
| `op_riven_cairn` | Riven Cairn | `S3` | Stealth / Survival | Wild-environ evasion & tracker | `pln_far_cairn` | — | `true` |
| `op_ines_valen` | Ines Valen | `S3` | Diplomacy / Royalty | Royal affiliation (`sov_chancellor_orla`) | `pln_valen_court` | — | `true` |
| `op_malik_orv` | Malik Orv | `S3` | Medical / Repair | Dual field medic & transport mechanic | `pln_solis_haven` | — | `false` |

### 5.2 Sovereign Directorate Commanders & Agents (`hegemony` — 14 Canonical Characters)

*`Starts in Reserve` shows template defaults in `characters.json`; individual scenarios override starting reserves via `reserveOperativeIds`. Trait labels identify character roles and declarative hooks in `characters.json`; Sera Kade and Malik Orv execute turn-start stack healing directly in Tiers 1–3.*

| Commander ID | Display Name | Tier | Role Archetype | Key Trait Identity / Notes | Starts in Reserve |
|---|---|---|---|---|---|
| `cmd_marcus_halden` | Sector Marshal Halden | `S1` | Garrison General | Fortified Command | `false` |
| `cmd_veronica_kess` | Inquisitor Kess | `S1` | Counter-Insurgency Hunter | Urban Sweep | `false` |
| `cmd_aldrich_vorn` | Commissar Vorn | `S1` | Political Commissar | Loyalty Decree | `false` |
| `cmd_helena_drake` | Captain Drake | `S1` | Orbital Patrol Commander | Orbital Cordon | `false` |
| `cmd_cassian_ruth` | Agent Ruth | `S1` | ISD Field Tracker | Wild Pursuit | `false` |
| `cmd_tiberius_varn` | High Admiral Breyer | `S2` | Naval Admiral | Fleet Supremacy (Military Combat tactician) | `false` |
| `cmd_sylvia_marn` | Prefect Marn | `S2` | Provincial Governor | Provincial Mandate (Diplomacy specialist) | `false` |
| `cmd_gideon_khor` | Colonel Khor | `S2` | Shock Assault Leader | Shock Assault (Military Combat tactician) | `false` |
| `cmd_nadia_crane` | Hunter-Agent Crane | `S2` | Covert Assassin | Sanction Hunter (Sanction Target specialist) | `true` |
| `cmd_octavius_greene` | Grand Marshal Greene | `S3` | Supreme Commander | Theater Coordination (Command Leadership specialist) | `false` |
| `cmd_beatrice_lor` | Director Lor | `S3` | ISD Chief | ISD Dragnet (Surveillance & ISD Interrogation coordinator) | `false` |
| `cmd_darius_kane` | Admiral Kane | `S3` | Dreadnought Commander | Orbital Barrage (Orbital Bombardment commander) | `true` |
| `cmd_valeria_sorn` | Envoy Sorn | `S3` | Sovereign Negotiator | Sovereign Negotiator (Diplomacy & Directorate Mandate envoy; royal affiliation `sov_chancellor_orla`) | `true` |
| `cmd_lorenz_falk` | Major Falk | `S3` | Frontier Enforcer | Frontier Enforcer (Counter-insurgency Search specialist) | `true` |

### 5.3 Regional Sovereigns (`sovereign` — 6 Canonical Sovereigns)

| Sovereign ID | Display Name | Province | Homeworld | Alignment Eligibility | Declared Threshold & Local Recruitment Bonus |
|---|---|---|---|---|---|
| `sov_archon_verek` | Archon Verek | `prov_rim_corridor` | `pln_sable_citadel` | `both` | Martial border lord; threshold `2`, local recruitment bonus `+2`, immobile |
| `sov_matriarch_sela` | Matriarch Sela | `prov_rim_corridor` | `pln_lumen_prime` | `both` | Free-port charter elder; threshold `2`, local recruitment bonus `+1`, immobile |
| `sov_chancellor_orla` | Chancellor Orla | `prov_core_meridian` | `pln_valen_court` | `both` | Core aristocratic house; threshold `3`, local recruitment bonus `+2`, immobile |
| `sov_warden_torv` | Iron Warden Torv | `prov_iron_veil` | `pln_ferrum_deep` | `both` | Foundry syndicate sovereign; threshold `2`, local recruitment bonus `+2`, immobile |
| `sov_guildmaster_tarik` | Guildmaster Tarik | `prov_iron_veil` | `pln_bellows_arc` | `both` | Korran smelter baron; threshold `2`, local recruitment bonus `+2`, immobile |
| `sov_oracle_nyx` | Archivist-Oracle Nyx | `prov_drift_expanse` | `pln_quiet_well` | `insurgent` | Reclusive Syrani keeper aligned exclusively with the Compact; threshold `2`, local recruitment bonus `+1`, immobile |

### 5.4 Military Unit Templates (`units.json` — 24 Canonical Templates)

*All **24** templates shipped in `data/units/units.json` (9 Hegemony + 15 Insurgent covering all 6 `environAffinity` terrain types across both static garrison and mobile `2/1` 3-FP Tier 1 lines, plus Tier 2–3 heavy space and elite templates). The 3 Tier 1 specialized mobile detachments precede `unit_ins_raider_corvette`, `unit_ins_blockade_runner`, and `unit_ins_compact_commandos` so two-letter Turn Garrison matches them first.*

| Unit ID | Role | Display Name | `unitClass` / `category` | `recruitmentCategory` / `environAffinity` | Key Mechanical Profile |
|---|---|---|---|---|---|
| `unit_heg_militia` | `hegemony` | Directorate Militia | `garrison` / `militia` | `any` / `—` | Low-cost planetary police; non-mobile surface defense |
| `unit_heg_line_regiment` | `hegemony` | Line Regiment | `ground` / `line` | `any` / `—` | Standard mobile infantry; urban/wild frontline backbone |
| `unit_heg_iron_vanguard` | `hegemony` | Iron Vanguard | `elite` / `line` | `any` / `—` | High-endurance shock troops (T2–T3); upkeep 1 (unpaid upkeep downgrades to `unit_heg_line_regiment` if available, otherwise removed) |
| `unit_heg_isd_hunters` | `hegemony` | ISD Hunter Squad | `specialist_ambush` / `patrol` | `any` / `—` | `ambushOnCharacterSearch: true`; counter-insurgency specialists *(T2–T3)* |
| `unit_heg_patrol_corvette` | `hegemony` | Patrol Corvette | `space` / `patrol` | `space` / `—` | Fast orbital interceptor (`canInterceptInOrbit: true`) |
| `unit_heg_carrier_wing` | `hegemony` | Assault Carrier | `space` / `space` *(T2–T3)* | `space` / `—` | High `transportCapacity` for interplanetary landings |
| `unit_heg_dreadnought_group` | `hegemony` | Dreadnought Group | `space` / `space` *(T2–T3)* | `space` / `—` | Heavy orbital battle group (`canRakeFire: true`, `canOrbitalAssault: true`); upkeep 1 (unpaid upkeep downgrades to `unit_heg_patrol_corvette` if available, otherwise removed) |
| `unit_heg_siege_barrage` | `hegemony` | Siege Barrage Wing | `space` / `space` *(T3)* | `space` / `—` | Tier 3 `atrocityCapabilities: ["devastate_environ"]` |
| `unit_heg_worldbreaker_array` | `hegemony` | Worldbreaker Array | `space` / `space` *(T3)* | `space` / `—` | Tier 3 `atrocityCapabilities: ["devastate_environ", "destroy_planet"]` |
| `unit_ins_uprising_militia` | `insurgent` | Uprising Militia | `detachment` / `insurgent_garrison` | `urban` / `urban` | `recruitmentSources: ["uprising"]`; non-mobile `terr_arcology` / `terr_foundry` planetary defenders |
| `unit_ins_canopy_militia` | `insurgent` | Canopy Uprising Militia | `detachment` / `insurgent_garrison` | `wild` / `wild` | `recruitmentSources: ["uprising"]`; non-mobile `terr_canopy` uprising defenders |
| `unit_ins_pelagic_militia` | `insurgent` | Pelagic Uprising Militia | `detachment` / `insurgent_garrison` | `wild` / `liquid` | `recruitmentSources: ["uprising"]`; non-mobile `terr_submerged` uprising defenders |
| `unit_ins_vault_militia` | `insurgent` | Citadel Uprising Militia | `detachment` / `insurgent_garrison` | `urban` / `subterranean` | `recruitmentSources: ["uprising"]`; non-mobile subterranean `terr_citadel` uprising defenders |
| `unit_ins_badlands_militia` | `insurgent` | Badlands Uprising Militia | `detachment` / `insurgent_garrison` | `wild` / `fire` | `recruitmentSources: ["uprising"]`; non-mobile `terr_badlands` uprising defenders |
| `unit_ins_crag_militia` | `insurgent` | Watchtower Uprising Militia | `detachment` / `insurgent_garrison` | `wild` / `air` | `recruitmentSources: ["uprising"]`; non-mobile high-altitude `terr_citadel` uprising defenders |
| `unit_ins_civic_cell` | `insurgent` | Civic Insurgent Cell | `detachment` / `insurgent_mobile` | `urban` / `urban` | Mobile `2/1`, `3 FP`; purchased under `urban` category |
| `unit_ins_frontier_rangers` | `insurgent` | Frontier Rangers | `detachment` / `insurgent_mobile` | `wild` / `wild` | Mobile `2/1`, `3 FP`; purchased under `wild` category |
| `unit_ins_badlands_raiders` | `insurgent` | Badlands Raider Column | `detachment` / `insurgent_mobile` | `wild` / `fire` | Mobile `2/1`, `3 FP`; purchased under `wild` category |
| `unit_ins_underlevel_runners` | `insurgent` | Underlevel Runners | `detachment` / `insurgent_mobile` | `urban` / `subterranean` | Mobile `2/1`, `3 FP`; Tier 1–3 subterranean detachment |
| `unit_ins_tidebreak_crew` | `insurgent` | Tidebreak Crew | `detachment` / `insurgent_mobile` | `wild` / `liquid` | Mobile `2/1`, `3 FP`; Tier 1–3 liquid detachment |
| `unit_ins_ridgewind_detachment` | `insurgent` | Ridgewind Detachment | `detachment` / `insurgent_mobile` | `wild` / `air` | Mobile `2/1`, `3 FP`; Tier 1–3 air detachment |
| `unit_ins_raider_corvette` | `insurgent` | Raider Corvette | `space` / `insurgent_mobile` | `space` / `air` | Tier 2–3 high-evasion mobile raider (`canInterceptInOrbit: true`) |
| `unit_ins_blockade_runner` | `insurgent` | Blockade Runner | `space` / `insurgent_mobile` | `space` / `liquid` | Tier 2–3 stealth transport carrier; hydro-capable blockade skimmer |
| `unit_ins_compact_commandos` | `insurgent` | Compact Commandos | `elite` / `insurgent_mobile` | `any` / `subterranean` | Tier 2–3 `recruitmentSources: ["hq_only"]`; elite covert strike battalion |

### 5.5 Original Possessions (`data/possessions/` — 24 Canonical Items)

> **Schema Note:** `pos_orbital_relay_slate` uses `classificationByProfile` (`faq`: `kind: "object"`; `as_printed`: `kind: "companion"`). All `companion` items set `countsAsPassenger: true` and `countsForHidingPenalty: false`. The 24-item Freehold Compact possession catalog comprises original campaign items shared across all scenarios.

| Possession ID | Display Name | `category` | `lifecycleMode` | Key Mechanical Hook |
|---|---|---|---|---|
| `pos_arc_carbine` | Arc Carbine | `weapon` | `reusable` | `+1` operative combat rating |
| `pos_pulse_sabre` | Pulse Sabre | `weapon` | `reusable` | `+2` operative combat rating in close assault |
| `pos_monowire_garrote` | Monowire Garrote | `weapon` | `reusable` | `+2` Targeted Elimination (`A`) draws & `+1` attacking hand-to-hand |
| `pos_breach_charges` | Breach Charges | `weapon` | `expended_to_pool` | `+2` Cell Sabotage (`S`) draws or flip an opponent Defense Base Down (Round 2+ mission-phase fight); returns to pool on use |
| `pos_needle_pistol` | Needle Pistol | `weapon` | `reusable` | Permanent `+1` combat and `+1` hiding vs. searches |
| `pos_stasis_bolas` | Stasis Bolas | `weapon` | `expended_to_pool` | `on_activated_use` with `targetFilter` (`detected: true, samePlanet: true`; disables target; sole-combatant capture/elimination) |
| `pos_thermal_lance` | Thermal Lance | `weapon` | `repairable` | `+3` combat in operative encounters (breaks on 6) |
| `pos_disruptor_rifle` | Disruptor Rifle | `weapon` | `repairable` | `+2` Firefight combat & `+1` Extract Detainees (`F`) draw (breaks on 6) |
| `pos_orbital_relay_slate` | Orbital Relay Slate | `object` (`faq`) / `companion` (`as_printed`) | `repairable` | Reveals enemy military units on the planet when searched (breaks on 6) |
| `pos_hushfield_emitter` | Hushfield Emitter | `object` | `repairable` | Flat `+4` hiding bonus even vs. multiple searchers (breaks on 3–6) |
| `pos_pdb_spoof_beacon` | PDB Spoof Beacon | `object` | `reusable` | Permanent `−1` effective PDB level during detection (Level 0 `up` becomes `down`) & `+2` hiding vs. military search |
| `pos_forged_transit_charter` | Forged Transit Charter | `object` | `expended_to_pool` | `+2` hiding against one enemy search; returns to pool |
| `pos_cipher_key_matrix` | Cipher Key Matrix | `object` | `reusable` | Permanent `+1` intelligence |
| `pos_med_nanokit` | Med-Nanokit | `object` | `repairable` | Full stack heal at turn start (breaks on 6; returns to pool) |
| `pos_field_rig_toolkit` | Field Rig Toolkit | `object` | `reusable` | Permanent `+1` Cell Sabotage (`S`) and Excise Raid (`H`) draw |
| `pos_chameleon_cloak` | Chameleon Cloak | `object` | `reusable` | Permanent `+1` hiding in any environ |
| `pos_holo_signet` | Holo-Signet | `object` | `reusable` | `+1` diplomacy on Charter Diplomacy (`D`) and Tier 2–3 Charter Petition (`E`) missions |
| `pos_flash_charge` | Flash-Screen Emitter | `object` | `reusable` | Permanent `−1` wound per combat round before Firefight 2× doubling |
| `pos_archive_decryptor` | Archive Decryptor | `object` | `repairable` | Ignores the first `creature` or sentry drone event (breaks on 6) |
| `pos_kestrel_hound` | Kestrel Hound | `companion` | `reusable` | `+1` combat in operative encounters; passenger seat only, no hiding penalty |
| `pos_clockwork_courier` | Clockwork Courier | `companion` | `repairable` | `+1` Field Reconnaissance (`I`) and Charter Diplomacy (`D`) draw (breaks on 6) |
| `pos_velari_wayfinder_drone` | Velari Wayfinder Drone | `companion` | `reusable` | Permanent `+1` Field Reconnaissance (`I`) draw in all tiers & `+1` navigation (Tier 2–3 hyperjumps); passenger seat only |
| `pos_syrani_scribe_automaton` | Syrani Scribe Automaton | `companion` | `repairable` | `+1` diplomacy on Charter Diplomacy (`D`) and Tier 2–3 Charter Petition (`E`) missions (breaks on 6) |
| `pos_pelagic_scout_probe` | Pelagic Scout Probe | `companion` | `repairable` | `+2` hiding in any environ (breaks on 6); passenger seat only, no hiding penalty |

### 5.6 Original Personal Transports (`data/possessions/` — 12 Canonical Transports)

| Transport ID | Display Name | Faction Scope | `genericHegemonyPool` | `nonRepairable` | Profile Summary |
|---|---|---|---|---|---|
| `trp_glass_wren` | *Glass Wren* | `insurgent` (named) | `false` | `false` | Fast diplomatic courier; high maneuver, light shields |
| `trp_cinder_dart` | *Cinder Dart* | `insurgent` (named) | `false` | `false` | Twin-burn recon interceptor; agile escape craft |
| `trp_salt_needle` | *Salt Needle* | `insurgent` (named) | `false` | `false` | Hydro-capable smuggling skiff; rugged hull |
| `trp_velar_kite` | *Velar Kite* | `insurgent` (named) | `false` | `false` | Long-range navigator yacht; superior jump stability |
| `trp_amber_lark` | *Amber Lark* | `insurgent` (named) | `false` | `false` | Armed blockade-runner; high passenger capacity |
| `trp_ghost_skiff` | *Ghost Skiff* | `insurgent` (named) | `false` | `true` | Prototype stealth hull; exceptional evasion, `nonRepairable: true` |
| `trp_iron_sparrow` | *Iron Sparrow* | `insurgent` (named) | `false` | `false` | Heavy-shielded Korran utility freighter |
| `trp_drifter_crow` | *Drifter Crow* | `insurgent` (named) | `false` | `false` | Ex-Directorate long-range picket sloop |
| `trp_dir_courier_alpha` | *Directorate Courier Alpha* | `hegemony` (named) | `false` | `false` | Exclusive officer command courier assigned to Sector Marshal Halden |
| `trp_dir_inquisitor_yacht` | *Inquisitor's Yacht* | `hegemony` (named) | `false` | `false` | Armored ISD command yacht assigned to Inquisitor Kess |
| `trp_dir_pool_cutter` | Directorate Pool Cutter | `hegemony` (pool) | `true` | `false` | Fleet-pool patrol cutter commanded by Captain Drake when issued at setup; reusable replacement pool |
| `trp_dir_pool_shuttle` | Directorate Pool Shuttle | `hegemony` (pool) | `true` | `false` | Standard administrative shuttle for garrison transfers |

---

## 6. Prose & Card Style Guide

1. **Briefings (80–140 words):** Open with the immediate strategic crisis in present tense, name the active star system or province, state the Freehold objective cleanly, and close with a single high-stakes warning.
2. **Mission Cards (10–25 words):** Lead with an active verb ("Slip past the dockyard cordon…", "Broadcast the charter frequency…"). Never repeat mechanical numbers already rendered by the UI from JSON schema fields.
3. **Action & Galactic Event Cards (12–25 words):** Crisp, telegraphic flavor ("An unscheduled freighter audit locks down every gantry on the spire."). Keep titles to 2–4 words.
4. **Tooltips & Tactical Hints:** Concise stat/glossary hints (one clause, `3–20 words`) and extended tactical rules hints (up to `55 words`) using plain domain terminology matching `starcell-engine` rules specs (`PDB`, `Unrest`, `Rebellion`, `Command Cell`, `HQ Sweep`).
5. **Clean-Room Check:** Before committing any text, verify zero third-party franchise terms, consistent Freehold Compact / Sovereign Directorate phrasing, and 100% alignment with the canonical `snake_case` IDs in `data/` and Sections 2–5.
