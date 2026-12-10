---
name: par-card
description: "Use when the user asks about their own Par Card data: Your golf rounds: scorecards hole by hole, scoring average, handicap trend, putts, fairways, greens and course history."
---

# Par Card

The `parcard` MCP server (https://mcp.adelyons.com/parcard/mcp) reads the user's own Par Card data: Your golf rounds: scorecards hole by hole, scoring average, handicap trend, putts, fairways, greens and course history.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`set_hole_stats`); confirm with them before each one.

- Use its tools (`list_rounds`, `round_detail`, `stats_summary`, `handicap_history`, `course_history`, `personal_records`, `my_profile`, `set_hole_stats`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `parcard` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Par Card app (Settings → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/parcard.
