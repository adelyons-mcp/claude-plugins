---
name: warranty-drawer
description: "Use when the user asks about their own Warranty Drawer data: Ask which warranties end soon, what you own by category or brand, serial numbers and possible recalls."
---

# Warranty Drawer

The `warrantydrawer` MCP server (https://mcp.adelyons.com/warrantydrawer/mcp) reads the user's own Warranty Drawer data: Ask which warranties end soon, what you own by category or brand, serial numbers and possible recalls.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`add_item`, `update_item`); confirm with them before each one.

- Use its tools (`expiring_soon`, `find_items`, `item_details`, `drawer_summary`, `recall_check`, `add_item`, `update_item`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `warrantydrawer` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Warranty Drawer app (Settings → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/warrantydrawer.
