# scripts

Per **Approach #3** ([CLEAN_ROOM_AND_LEGAL.md](../docs/CLEAN_ROOM_AND_LEGAL.md)), **zero executable scripts or JS/TS code live in `freehold-protocol`**.

All campaign verification and testing CLIs are owned by **[starcell-engine](https://github.com/sachamm/starcell-engine)** and invoked via `.github/workflows/ci.yml` against the engine commit pinned in `starcell-engine.lock.json`:

- `validate-campaign` — Draft 2020-12 JSON Schema & cross-reference validation
- `check-clean-room --mode campaign` — Strict originality & third-party IP guard
- `check-provenance` — `assets/SOURCES.md` bijection & SPDX license verification
- `sanitize-svg` — Static SVG security sanitization
- `check-deck-balance` — Action Deck balance checks (and Galactic Event Deck when present)
- `smoke-tiers` — Headless deterministic AI smoke benchmark runner
