# Campaign Design — Freehold Protocol

## Core Premise & Player Perspective

**Freehold Protocol** is designed primarily around the **Rebel / Insurgent** experience (`defaultPlayerRole: "insurgent"`), pitting a human Rebel commander against Starcell Engine's **Imperial / Hegemony AI**.

You start outgunned, scattered, and operating from the shadows:
- Protect and relocate your **hidden command base** as regime patrol sweeps tighten.
- Dispatch small teams of **named operatives** on high-stakes missions—diplomacy, intelligence gathering, sabotage, recruitment, and prison breaks.
- Shift **planetary loyalties** from subjugated or neutral toward open rebellion.
- Survive naval blockades, planetary garrisons, and hunter-killer agents until the coalition can win a decisive political or military victory.

*(Note: Because Starcell Engine supports dual-side AI, `playableRoles` still declares both `insurgent` and `hegemony` for AI-vs-AI balance testing and sandbox play. A dedicated **Empire-focused campaign**—with Imperial narrative framing, briefings, and regime-specific scenarios—is planned as a separate future repository.)*

## Tiered Scenario Ladder

Following the classic wargame tradition of progressive complexity, *Freehold Protocol* will ship with three escalating scenarios:

1. **Scenario 1 — Single Sector ("First Spark"):**
   - 1 compact star sector (~4–6 star systems), small operative roster, short turn count.
   - Ideal for learning covert missions, planetary environs, search sweeps, and testing early engine milestones.
2. **Scenario 2 — Regional Province ("Rim Corridor"):**
   - 1 full province (~10–15 star systems), naval patrols, planetary loyalty cascades, secret-base relocation, and mid-scale fleet actions.
3. **Scenario 3 — Full Galactic Campaign ("Freehold Protocol"):**
   - Multi-province galactic map, full operative rosters, full event/action decks, strategic fleets, faction-wide diplomacy, and long-horizon victory conditions.

## Future Empire Campaign Compatibility

Keep all faction, galaxy, and unit definitions structurally clean so a future **Imperial-side sibling campaign** can either:
- Reuse the shared galactic universe from the opposite vantage point (crushing the insurgency), or
- Introduce a later era/crisis on the exact same Starcell Engine data contract.
