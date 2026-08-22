Show Memlin status: call the `memlin_status` MCP tool (no arguments) and relay
its `summary` field verbatim. It reports auth (access-token presence, expiry +
refresh state), the bound account and project, MCP routing/host, last sync, and
pending local changes — read from `~/.config/memlin/` by the local stdio MCP
server. Prefer this tool over a terminal command. If the tool is unavailable,
direct the user to **Memlin Companion → Integrations → Cursor → Check now**. If
Companion reports that Cursor must restart, tell them to follow Companion's
restart prompt; do not provide editor-side recovery steps. If sign-in is still
missing, direct them to `/memlin-login`; do not claim a Command Palette sign-in
action exists.
