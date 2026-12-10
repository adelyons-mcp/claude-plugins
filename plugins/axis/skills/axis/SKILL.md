---
name: axis
description: "Use when the user asks about their own aXis data: Ask about your training and physique: workouts, lifts over time, body-fat and measurement trends, symmetry, food totals."
---

# aXis

The `axis` MCP server (https://mcp.adelyons.com/axis/mcp) reads the user's own aXis data: Ask about your training and physique: workouts, lifts over time, body-fat and measurement trends, symmetry, food totals.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`log_food`, `log_body_measurement`); confirm with them before each one.

- Use its tools (`period_summary`, `exercise_history`, `list_workouts`, `body_trend`, `symmetry_report`, `food_summary`, `log_food`, `log_body_measurement`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `axis` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the aXis app (Profile → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/axis.
