---
name: voice-to-task-crm
description: "Use when the user asks about their own Voice To Task CRM data: Ask about your jobs, clients, follow-up tasks and unpaid invoices."
---

# Voice To Task CRM

The `vtt` MCP server (https://mcp.adelyons.com/vtt/mcp) reads the user's own Voice To Task CRM data: Ask about your jobs, clients, follow-up tasks and unpaid invoices.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`add_task`, `complete_task`, `add_client_note`, `add_client`); confirm with them before each one.

- Use its tools (`list_tasks`, `find_clients`, `client_history`, `recent_jobs`, `search_notes`, `money_summary`, `add_task`, `complete_task`, `add_client_note`, `add_client`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `vtt` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Voice To Task CRM app (Settings → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/vtt.
