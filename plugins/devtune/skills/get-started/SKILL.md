---
name: get-started
description: Use right after DevTune is added, or when the user asks which DevTune project is connected, what the plugin can do, or why a DevTune tool was refused.
---

# Get started with DevTune

Confirm what the connection can reach, then show the user one useful number.
Run each operation below through code mode, as the devtune skill describes.

1. Call `devtune_get_connection_context`. Tell the user the project name and
   its domains. If `paused` is true, say the project is paused, so most changes
   are refused until it is resumed. Resume it with `devtune_set_project_paused`
   only if the user approves: its schedules restart and spend credits.
2. Read `scopes` and `features` and tell the user, in plain words, what this
   connection can do: read data only, or also manage prompts and
   actions. Don't list raw scope strings unless the user asks.
3. Call `devtune_get_visibility_summary` for the last 30 days. Report brand
   awareness, citation presence and share of voice, and name the platforms the
   summary lists as reportable. If a value is null or a platform has no
   data, report it as not measured. Don't report it as zero.
4. Offer three next steps: compare against competitors, review the Actions
   queue, or check AI Traffic.

If the first call fails with an authorization error, tell the user to
reconnect DevTune and choose the project again. To use a different project,
they reconnect and choose that project, because each connection reaches one
project.
