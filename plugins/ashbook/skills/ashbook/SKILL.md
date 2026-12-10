---
name: ashbook
description: "Use when the user asks about their own Ashbook data: Ask what's in your humidors, what's low or at its peak, how the climate has held, and what you rated best."
---

# Ashbook

The `ashbook` MCP server (https://mcp.adelyons.com/ashbook/mcp) reads the user's own Ashbook data: Ask what's in your humidors, what's low or at its peak, how the climate has held, and what you rated best.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`add_to_humidor`, `log_smoke`); confirm with them before each one.

- Use its tools (`humidor_overview`, `find_stock`, `low_stock`, `recent_receiving`, `stock_movement`, `climate_history`, `tasting_journal`, `add_to_humidor`, `log_smoke`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `ashbook` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Ashbook app (Settings → Connect an AI assistant (web edition: Account → Connect an AI assistant)). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/ashbook.
