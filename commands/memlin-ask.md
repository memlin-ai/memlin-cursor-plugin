Ask the team's Memlin workspace a natural-language question. Call the
`memlin_resolve_task` MCP tool with the text after `/memlin-ask` as `task` and
an appropriate `max_tokens`, then answer from the returned memory, skills,
approved goals, schemas, and decisions. Honor approved goals and REQUIRED or
PINNED decisions/directives as constraints; use other decisions as cited
context. For any missing topic, use `memlin_search_memory` within the linked
project and open relevant notes with `memlin_get_document`. Include document
paths and versions as citations. Report denied or failed reads as unverified
and preserve the user's permissions. Use only the Memlin MCP tools.
