---
name: body-recomposition-tracker
description: "Use when the user asks about their own Body Recomposition Tracker data: Your weight and body trackers, custom metrics, food diary, workouts, meal plans and logging streaks."
---

# Body Recomposition Tracker

The `strivly` MCP server (https://mcp.adelyons.com/strivly/mcp) reads the user's own Body Recomposition Tracker data: Your weight and body trackers, custom metrics, food diary, workouts, meal plans and logging streaks.
If the person ticked "Also let it make changes" when connecting, it can also add entries (`log_food`, `log_tracker_value`); confirm with them before each one.

- Use its tools (`list_trackers`, `tracker_history`, `food_summary`, `workouts`, `meal_plans`, `streaks_and_recent`, `profile_and_plan`, `log_food`, `log_tracker_value`) whenever the user asks about this data, rather than guessing.
- The first call needs sign-in. Tell the user to run `/mcp`, pick `strivly` and choose
  Authenticate; their browser opens the mcp.adelyons.com authorize page, where they type the
  8-character code from the Body Recomposition Tracker app (Settings → Pro → Connect an AI assistant). The code works once, for ten minutes.
- If they don't have the app, or its plan doesn't include assistants, point them to https://mcp.adelyons.com/strivly.
