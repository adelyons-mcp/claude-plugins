---
name: bookstore-counter
description: "Use when the user asks about their own Bookstore Counter data: Ask about your bookstore: what sold, slow and dead stock, what to reorder, sections, vendors and returns due."
---

# Bookstore Counter

The `bookstorecounter` MCP server (https://mcp.adelyons.com/bookstorecounter/mcp) reads the user's own Bookstore Counter data: Ask about your bookstore: what sold, slow and dead stock, what to reorder, sections, vendors and returns due.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`set_shelf_talker`); confirm with them before each one.

- Use its tools (`sales_summary`, `slow_movers`, `find_titles`, `reorder_list`, `sections_summary`, `vendor_summary`, `returns_due`, `set_shelf_talker`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `bookstorecounter` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Bookstore Counter app (Settings (the stock card) → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/bookstorecounter.
