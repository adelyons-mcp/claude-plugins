---
name: dementia-caregiver-log
description: "Use when the user asks about their own Dementia Caregiver Log data: Ask about the week, patterns by time of day, and a summary of the care log to bring to an appointment."
---

# Dementia Caregiver Log

The `anchorly` MCP server (https://mcp.adelyons.com/anchorly/mcp) reads the user's own Dementia Caregiver Log data: Ask about the week, patterns by time of day, and a summary of the care log to bring to an appointment.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`log_moment`); confirm with them before each one.

- Use its tools (`period_summary`, `moments_by_time_of_day`, `last_time`, `search_log`, `visit_summary`, `log_moment`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `anchorly` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Dementia Caregiver Log app (Settings → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/anchorly.
