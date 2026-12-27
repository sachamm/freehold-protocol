# tests

Per **Approach #3** ([IMPLEMENTATION_PLAN.md](../docs/IMPLEMENTATION_PLAN.md) §2.1 & invariant R2), **no executable test code lives in `freehold-protocol`**. All automated engine, rules, AI, schema, and UI test suites reside in **[starcell-engine](https://github.com/sachamm/starcell-engine)**.

This directory holds **declarative JSON Arena benchmark configurations** under `tests/balance/` (e.g., `first-spark.json`, `rim-corridor.json`, `freehold-protocol.json`) consumed by `starcell-engine`'s `run-arena` CLI via CI using the engine commit pinned in `starcell-engine.lock.json`.
