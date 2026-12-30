# Clean-Room Policy & Legal Notes — Freehold Protocol

> **Disclaimer:** This document records project content-originality rules and general IP principles for contributors. It is not formal legal advice.

## 1. Original Setting Guarantee

**Freehold Protocol** is a **100% original science-fiction campaign** built for **Starcell Engine** under **Approach #3** (clean-room engine + separate original campaign pack).

While the underlying strategy mechanics are inspired by classic asymmetric galactic-rebellion tabletop wargames, **zero copyrighted creative expression** from any third-party tabletop wargame, film, novel, or franchise may enter this repository. Deck frequencies, result odds, and the Classic preset's setup values may follow established genre mechanics; names, text, briefings, card layouts, and artwork are original.

## 2. Hard Rules for Campaign Content

1. **Original Worldbuilding & Names:** Every planet, star system, province, faction, species, creature, vessel class, operative, and event title must be newly invented. Do not reuse or thinly disguise proper nouns from existing board games, films, or novels.
2. **Original Prose Only:** All briefings, event cards, mission descriptions, Galactic/Sector Guide entries, and tooltips must be written from scratch. Never copy, transcribe, or lightly reword published rulebooks, third-party card text or layouts, or encounter prose.
3. **Original & Documented Assets:** Every map, portrait, icon, font, or audio file added under `assets/` must be either newly created (by a contributor or authorized tool) or sourced under an explicitly MIT-compatible / CC0 / CC-BY license, and **must be recorded in `assets/SOURCES.md`** before merging.
4. **No Scanned or Ripped Material:** Never commit scans of physical board-game components, extracted virtual-tabletop mod assets, or commercial illustrations.
5. **No Implied Affiliation:** Do not use third-party publisher, studio, or franchise trademarks in campaign titles, banners, or store/repo branding.

## 3. Clean-Room Separation From the Engine

- `freehold-protocol` contains **only data, lore, scenarios, and media assets** conforming to the Starcell Engine schema (`starcell-engine/docs/DATA_CONTRACT.md`).
- Game logic, rules math, and AI code belong in `starcell-engine`, not here.
- Event and mission mechanics must use Starcell Engine's declarative JSON primitives rather than custom scripts.

## 4. MIT License Scope

All original campaign data, lore, documentation, and assets authored for this repository are released under the [MIT License](../LICENSE). Any third-party permissive assets (if ever included) must have their license terms clearly listed in `assets/SOURCES.md`.
