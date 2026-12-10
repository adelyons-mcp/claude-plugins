---
name: cursivelens
description: "Use when the user asks about their own CursiveLens data: Ask about your transcribed family papers: search letters, wills and census pages, people, places and a timeline."
---

# CursiveLens

The `cursivelens` MCP server (https://mcp.adelyons.com/cursivelens/mcp) reads the user's own CursiveLens data: Ask about your transcribed family papers: search letters, wills and census pages, people, places and a timeline.
It is read-only.

- Use its tools (`search_documents`, `list_documents`, `people_index`, `timeline`, `get_document`, `search_records`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `cursivelens` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the CursiveLens app (Settings → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/cursivelens.
