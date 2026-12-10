---
name: canning-tracker-and-pantry-log
description: "Use when the user asks about their own Canning Tracker & Pantry Log data: Ask what's on your canning shelf, what to eat first, and what you put up this season."
---

# Canning Tracker & Pantry Log

The `putby` MCP server (https://mcp.adelyons.com/putby/mcp) reads the user's own Canning Tracker & Pantry Log data: Ask what's on your canning shelf, what to eat first, and what you put up this season.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`add_batch`); confirm with them before each one.

- Use its tools (`shelf_inventory`, `use_first`, `list_batches`, `food_history`, `season_summary`, `list_ferments`, `add_batch`, `mark_jars_used`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `putby` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Canning Tracker & Pantry Log app (Settings → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/putby.
