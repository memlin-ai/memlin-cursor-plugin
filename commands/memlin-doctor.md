Run the Cursor-native Memlin diagnostic. This command is MCP-only: never use a
terminal, shell, PATH lookup, or another agent's plugin directory, including as
a fallback when a tool is unavailable.

1. Call `memlin_status` and relay its `summary` exactly.
2. Call `memlin_resolve_task` with task `Memlin doctor connectivity check`,
   `project_id` `null`, kinds `["memory"]`, and `max_tokens` `300`. The
   explicit null is diagnostic account scope: it lets doctor verify MCP and
   audit delivery even when the current folder is intentionally unlinked.
3. Report **pass** only when status identifies the host as `cursor`, reports a
   concrete Memlin version, and the resolve returns an audit id. Otherwise
   report the failed check and its exact reason.

An unlinked workspace is not a doctor failure. Never tell the user to link a
workspace or reload Cursor merely to complete this diagnostic.

If either MCP tool is unavailable, stop immediately. Report that Cursor's native
Memlin MCP server is not active, tell the user to update Memlin in Companion,
and tell them the updated integration activates the next time they normally
reload Cursor after finishing their current work. Do not attempt a substitute
diagnostic.
