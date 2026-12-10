---
name: pitch-and-swing-lab
description: "Use when the user asks about their own Pitch And Swing Lab data: Ask about your swings and throws: bat and arm speed trends, personal bests, sessions and what to work on."
---

# Pitch And Swing Lab

The `pitchandswing` MCP server (https://mcp.adelyons.com/pitchandswing/mcp) reads the user's own Pitch And Swing Lab data: Ask about your swings and throws: bat and arm speed trends, personal bests, sessions and what to work on.
It is read-only.

- Use its tools (`list_reps`, `metric_trend`, `personal_bests`, `list_sessions`, `coaching_notes`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `pitchandswing` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Pitch And Swing Lab app (Home → Account & web → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/pitchandswing.
