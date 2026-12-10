---
name: pawncounter
description: "Use when the user asks about their own PawnCounter data: Ask about your pawn shop: sales and margins, aged stock, the loan book, item history, and the counter's offers and counts."
---

# PawnCounter

The `pawncounter` MCP server (https://mcp.adelyons.com/pawncounter/mcp) reads the user's own PawnCounter data: Ask about your pawn shop: sales and margins, aged stock, the loan book, item history, and the counter's offers and counts.
It is read-only.

- Use its tools (`shop_overview`, `sales_summary`, `aged_inventory`, `find_items`, `category_performance`, `loan_book`, `phone_activity`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `pawncounter` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the PawnCounter app (Pawn Counter app → the back of the ticket (settings) → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/pawncounter.
