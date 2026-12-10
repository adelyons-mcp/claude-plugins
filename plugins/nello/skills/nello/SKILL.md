---
name: nello
description: "Use when the user asks about their own Nello data: Ask about the week, meltdown patterns, the last time something happened, and a summary for the doctor or IEP team."
---

# Nello

The `nello` MCP server (https://mcp.adelyons.com/nello/mcp) reads the user's own Nello data: Ask about the week, meltdown patterns, the last time something happened, and a summary for the doctor or IEP team.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`log_meltdown`); confirm with them before each one.

- Use its tools (`period_summary`, `meltdown_patterns`, `list_meltdowns`, `last_time`, `search_log`, `report_summary`, `log_meltdown`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `nello` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Nello app (Export & reports → Connect an AI assistant (web: Family and devices)). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/nello.
