---
name: volley-velocity
description: "Use when the user asks about their own Volley Velocity data: Your measured spikes: ball speed, Power Score, personal records, best sessions and your team's board."
---

# Volley Velocity

The `volleyvelocity` MCP server (https://mcp.adelyons.com/volleyvelocity/mcp) reads the user's own Volley Velocity data: Your measured spikes: ball speed, Power Score, personal records, best sessions and your team's board.
It is read-only.

- Use its tools (`list_hits`, `speed_trend`, `personal_records`, `best_sessions`, `my_profile`, `team_leaderboard`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `volleyvelocity` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Volley Velocity app (Settings → Subscription → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/volleyvelocity.
