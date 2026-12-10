---
name: beekeeping-hive-journal
description: "Use when the user asks about their own Beekeeping Hive Journal data: Ask about your hives, inspections, mite counts, treatments and honey harvests."
---

# Beekeeping Hive Journal

The `combwise` MCP server (https://mcp.adelyons.com/combwise/mcp) reads the user's own Beekeeping Hive Journal data: Ask about your hives, inspections, mite counts, treatments and honey harvests.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`add_inspection`); confirm with them before each one.

- Use its tools (`list_hives`, `search_inspections`, `hive_trends`, `treatments_and_harvests`, `needs_attention`, `add_inspection`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `combwise` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Beekeeping Hive Journal app (Backup & export → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/combwise.
