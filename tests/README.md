# tests

Per **Approach #3** ([CLEAN_ROOM_AND_LEGAL.md](../docs/CLEAN_ROOM_AND_LEGAL.md)), **no executable test code lives in `freehold-protocol`**. All automated engine, rules, AI, schema, and UI test suites reside in **[starcell-engine](https://github.com/sachamm/starcell-engine)**.

This directory holds **declarative JSON release-acceptance Arena benchmark targets** under `tests/balance/` (`first-spark.json` covering `scn_first_spark` and `scn_kestrel_flashpoint`, and `star-system-classic.json` covering the intentionally asymmetric Hard Classic-Format Challenge preset `scn_first_spark_classic`). The current GitHub Actions workflow runs 5-seed headless smoke checks (`smoke-tiers.js`) across all 3 Star System scenarios rather than the full 1,300-pair Arena acceptance suite.
