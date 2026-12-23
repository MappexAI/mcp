---
name: game-idea-validation
description: Use Mappex MCP to stress-test a game pitch against shipped Steam games, identify audience risks and choose a prototype experiment.
---

# Evaluate a game idea

Example request — Would a cozy extraction game with no combat work for solo players?

## Connect and scope

Use the Mappex MCP server. If unavailable, direct the user to [create a key](https://mappex.ai/integrations/mcp) and configure `https://mappex.ai/api/mcp` with a Bearer token in their client’s secret settings. See [setup](https://mappex.ai/features/mcp). Never ask for a key in chat.

Check `get_mcp_status` for free. Successful data calls cost one credit each. Respect the user’s budget, reuse results and stop on insufficient credits. Do not start reports, buy credits or unlock content.

Resolve titles with `search_games` unless Steam app IDs are known. Check for sequels and remakes. Use the connected tools’ argument schemas. If coverage is missing, name the gap and narrow the conclusion.

## Research

1. State the player fantasy, repeated action and uncertain assumption. If the loop is missing, ask what the player does minute to minute.
2. Pick one comparison for the loop and another for the audience. Explain the mismatch in each. Read `get_design_pillars` and the default summary of `get_emergent_strategic_insights` for both.
3. Pair the strongest supporting signal with the strongest contrary evidence. Explain what would have to transfer to the proposed game. Review sentiment alone cannot establish sales potential.
4. Recommend prototype, revise or pause. Specify the smallest playable scenario, a behavior to observe and a result that would reverse the recommendation. Label proposed thresholds as hypotheses.

Cite each game with its Mappex overview at `https://mappex.ai/game/<steam_app_id>/overview`. Paraphrase evidence without reviewer details. Clearly separate reported findings from design advice.
