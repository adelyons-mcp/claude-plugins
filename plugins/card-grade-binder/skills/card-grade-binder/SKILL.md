---
name: card-grade-binder
description: "Use when the user asks about their own Card Grade Binder data: Ask about your card binders: what they're worth, set completion, movers, raw cards worth grading."
---

# Card Grade Binder

The `cardgradebinder` MCP server (https://mcp.adelyons.com/cardgradebinder/mcp) reads the user's own Card Grade Binder data: Ask about your card binders: what they're worth, set completion, movers, raw cards worth grading.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`set_completion`); confirm with them before each one.

- Use its tools (`search_cards`, `binder_summary`, `set_completion`, `movers`, `grading_candidates`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `cardgradebinder` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Card Grade Binder app (Back cover → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/cardgradebinder.
