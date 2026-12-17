Run the Cursor-native Memlin diagnostic using only its MCP tools. Never use
the terminal, a PATH lookup, or another agent's plugin directory as a fallback.

1. Call `memlin_status` and relay its `summary` exactly. Stop here for an
   unlinked workspace. An unlinked workspace is not a doctor failure. Mark
   the remaining checks untested and leave the binding alone.
2. Call `memlin_resolve_task` with task `Memlin doctor connectivity check` and
   kinds `["memory"]`. Use the linked project ID and active folder. Use
   `project_id` `null` only for an explicitly configured account scope.
   Never widen scope to retry a failure.
3. Report **connection verified** only when status identifies the host as `cursor`,
   reports a concrete Memlin version, and the resolve returns an audit id.
4. For a linked project, separately check memory access. Call
   `memlin_search_memory` with that project ID, query `project overview`, kinds
   `["memory"]`, and limit 3. If a project-scoped hit exists, use its ID in
   `memlin_get_document`. Verify the document and project IDs. Report search
   and document access separately, without revealing titles or contents.
   If no project note matched, report the read as untested.

On failure, stop and identify the step and tool. Distinguish a permissions
denial from a timeout, a missing tool, or a sign-in error. For a denial, let
the user or administrator review only the blocked read in Cursor. Do not
change settings or bypass a denial. If the tool is missing, check the Cursor
integration in Memlin Companion. Never infer an empty memory from a failed call.
