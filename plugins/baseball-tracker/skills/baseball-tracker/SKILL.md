---
name: baseball-tracker
description: "Use when the user asks about their own Baseball Tracker data: Ask about your velocity, bat speed and sprint trends, your games' box scores and your team's roster."
---

# Baseball Tracker

The `baseballtracker` MCP server (https://mcp.adelyons.com/baseballtracker/mcp) reads the user's own Baseball Tracker data: Ask about your velocity, bat speed and sprint trends, your games' box scores and your team's roster.
It is read-only.

- Use its tools (`velocity_trend`, `list_readings`, `list_games`, `game_details`, `team_roster`, `player_game_log`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `baseballtracker` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Baseball Tracker app (Profile (Settings in coach mode) → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/baseballtracker.
