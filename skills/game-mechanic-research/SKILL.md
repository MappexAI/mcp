---
name: game-mechanic-research
description: Use Mappex MCP to compare how shipped games implement a mechanic and turn player feedback into a design choice and playtest.
---

# Research a game mechanic

Example request — How should our roguelite handle rerolls without making builds feel automatic?

## Connect and scope

Use the Mappex MCP server. If unavailable, direct the user to [create a key](https://mappex.ai/integrations/mcp) and configure `https://mappex.ai/api/mcp` with a Bearer token in their client’s secret settings. See [setup](https://mappex.ai/features/mcp). Never ask for a key in chat.

Check `get_mcp_status` for free. Successful data calls cost one credit each. Respect the user’s budget, reuse results and stop on insufficient credits. Do not start reports, buy credits or unlock content.

Resolve titles with `search_games` unless Steam app IDs are known. Check for sequels and remakes. Use the connected tools’ argument schemas. If coverage is missing, name the gap and narrow the conclusion.

## Research

1. Define the decision the mechanic gives the player and the constraint it must preserve. Select two games with different approaches to that decision.
2. Read `get_game_learnings` and `get_game_key_tensions` for each. Use `get_design_pillars` when the surrounding loop might explain different reactions.
3. Compare trigger, player choice, cost, consequence and reported friction in a compact table. Mark undocumented rules unknown. Never infer exact tuning values from player sentiment.
4. Recommend one implementation for the stated constraint. Give a concrete before-and-after play example, the most likely exploit or frustration and a playtest that distinguishes the options.

Cite each game with its Mappex overview at `https://mappex.ai/game/<steam_app_id>/overview`. Paraphrase evidence without reviewer details. Clearly separate reported findings from design advice.
