---
name: proteinonly
description: "Use when the user asks about their own ProteinOnly data: Ask how much protein you've had today or this week, your streak, averages and best protein sources."
---

# ProteinOnly

The `proteinonly` MCP server (https://mcp.adelyons.com/proteinonly/mcp) reads the user's own ProteinOnly data: Ask how much protein you've had today or this week, your streak, averages and best protein sources.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`log_food`); confirm with them before each one.

- Use its tools (`day_log`, `protein_summary`, `streaks`, `top_sources`, `find_food`, `weekly_trend`, `log_food`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `proteinonly` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the ProteinOnly app (Settings → Connect an AI assistant (web edition: Account → Connect an AI assistant)). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/proteinonly.
