# tests

Planned campaign verification checks:
- JSON Schema validation against `starcell-engine/schemas/`
- Referential integrity (every scenario/character/mission reference resolves cleanly)
- Asset provenance check (every file in `assets/` has an entry in `assets/SOURCES.md`)
- Headless balance smoke tests run via `starcell-engine`
