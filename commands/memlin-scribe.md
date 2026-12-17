Capture this session into Memlin: call the `memlin_capture_session` MCP tool
with the conversation as its `transcript` (alternating `### user` /
`### assistant` turns). It extracts decisions, memories, and skills established
in this session and proposes them in your Memlin inbox. Report what was
proposed.

Do not run bare `memlin scribe` here. Outside Claude Code it cannot tell which
session is this one, so it reads nothing, sends nothing and exits 2. To capture
a saved transcript file instead, run `memlin scribe --file <path>`.
