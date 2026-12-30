# tests

Per **Approach #3** ([IMPLEMENTATION_PLAN.md](../docs/IMPLEMENTATION_PLAN.md) §2.1 & invariant R2), **no executable test code lives in `freehold-protocol`**. All automated engine, rules, AI, schema, and UI test suites reside in **[starcell-engine](https://github.com/sachamm/starcell-engine)**.

This directory holds **declarative JSON release-acceptance Arena benchmark targets** under `tests/balance/` (`first-spark.json`, `star-system-classic.json`, `rim-corridor.json`, `freehold-protocol.json`, `freehold-protocol-classic.json`). Note that `star-system-classic.json` documents the intentionally asymmetric Hard / Very Hard Classic-Format Challenge targets separately from balanced standard scenarios. The current GitHub Actions workflow runs 5-seed multi-tier headless smoke checks (`smoke-tiers.js`) across all 7 scenarios rather than the full 1,300-pair Arena acceptance suite.
