---
name: steam-review-analysis
description: Use Mappex MCP to compare recurring Steam player complaints, praise and design tradeoffs for named games or competitors.
---

# Analyze Steam reviews

Example request — Compare what players dislike about traversal in Nine Sols and Hollow Knight.

## Connect and scope

Use the Mappex MCP server. If unavailable, direct the user to [create a key](https://mappex.ai/integrations/mcp) and configure `https://mappex.ai/api/mcp` with a Bearer token in their client’s secret settings. See [setup](https://mappex.ai/features/mcp). Never ask for a key in chat.

Check `get_mcp_status` for free. Successful data calls cost one credit each. Respect the user’s budget, reuse results and stop on insufficient credits. Do not start reports, buy credits or unlock content.

Resolve titles with `search_games` unless Steam app IDs are known. Check for sequels and remakes. Use the connected tools’ argument schemas. If coverage is missing, name the gap and narrow the conclusion.

## Research

1. Read `get_game_overview` for each game. Record coverage and any sample or period limitations.
2. Use `get_game_key_tensions` to identify where the same design choice helps one player and frustrates another. Check the strongest complaint against `get_game_learnings` for counterexamples.
3. Lead with the decision. For each recurring theme give the affected game, player goal, friction and what players want preserved. Separate shared patterns from single-game observations.
4. End with one change to test and a guardrail for the experience it might damage. Never turn a theme count into a percentage of players.

Cite each game with its Mappex overview at `https://mappex.ai/game/<steam_app_id>/overview`. Paraphrase evidence without reviewer details. Clearly separate reported findings from design advice.
