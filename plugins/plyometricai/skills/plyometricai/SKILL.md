---
name: plyometricai
description: "Use when the user asks about their own PlyoMetricAI data: Ask about your vertical jump: measured jumps, your trend and PR, your training plan and log."
---

# PlyoMetricAI

The `plyometricai` MCP server (https://mcp.adelyons.com/plyometricai/mcp) reads the user's own PlyoMetricAI data: Ask about your vertical jump: measured jumps, your trend and PR, your training plan and log.
It is read-only.

- Use its tools (`list_jumps`, `jump_trend`, `personal_best`, `plan_progress`, `training_log`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `plyometricai` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the PlyoMetricAI app (Settings → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/plyometricai.
