---
name: shot-form-lab
description: "Use when the user asks about their own Shot Form Lab data: Ask about your basketball shot form: which fundamentals improved or slipped, trends, sessions."
---

# Shot Form Lab

The `shotformlab` MCP server (https://mcp.adelyons.com/shotformlab/mcp) reads the user's own Shot Form Lab data: Ask about your basketball shot form: which fundamentals improved or slipped, trends, sessions.
It is read-only.

- Use its tools (`list_shots`, `form_trend`, `fundamentals_report`, `list_sessions`, `player_overview`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `shotformlab` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Shot Form Lab app (Locker room → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/shotformlab.
