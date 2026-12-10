---
name: cold-plunge-journal
description: "Use when the user asks about their own Cold Plunge Journal data: Ask about your cold plunges: sessions, water temperature and duration trends, streaks and personal bests."
---

# Cold Plunge Journal

The `kelvin` MCP server (https://mcp.adelyons.com/kelvin/mcp) reads the user's own Cold Plunge Journal data: Ask about your cold plunges: sessions, water temperature and duration trends, streaks and personal bests.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`log_plunge`); confirm with them before each one.

- Use its tools (`list_sessions`, `plunge_trends`, `streaks`, `personal_bests`, `log_plunge`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `kelvin` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Cold Plunge Journal app (Settings → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/kelvin.
