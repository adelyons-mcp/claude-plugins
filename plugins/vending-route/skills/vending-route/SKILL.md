---
name: vending-route
description: "Use when the user asks about their own Vending Route data: Ask about your vending route: sales by machine, location or product, low and empty coils, last visits, routes and commissions owed."
---

# Vending Route

The `vendingroute` MCP server (https://mcp.adelyons.com/vendingroute/mcp) reads the user's own Vending Route data: Ask about your vending route: sales by machine, location or product, low and empty coils, last visits, routes and commissions owed.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`set_location_access_notes`, `set_machine_place`); confirm with them before each one.

- Use its tools (`sales_summary`, `low_stock`, `machines_overview`, `route_summary`, `commissions`, `set_location_access_notes`, `set_machine_place`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `vendingroute` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Vending Route app (More → Settings and account → Connect an AI assistant (web: Account & billing)). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/vendingroute.
