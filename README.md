# @memlin/cursor-plugin

The Memlin integration for the Cursor IDE — the Cursor counterpart of the
Claude Code plugin (`apps/cli-plugin`). It shares the host-agnostic engine in
`@memlin/plugin-core`; this app holds only the Cursor-specific surface.

## What it ships

| File                               | Cursor surface                    |
| ---------------------------------- | --------------------------------- |
| `.cursor-plugin/plugin.json`       | native Cursor plugin manifest     |
| `mcp.json`                         | bundled local `memlin` MCP server |
| `rules/memlin.mdc`                 | always-applied resolver rule      |
| `commands/*.md`                    | `/memlin-*` slash commands        |
| `hooks/hooks.json` + `src/hooks/*` | native plugin lifecycle hooks     |

## Hooks

- **`sessionStart`** — pulls the project's plans and injects a Memlin status
  note via `additional_context`.
- **`beforeSubmitPrompt`** — resolves Memlin context for the prompt and
  returns it as a best-effort `additional_context` extension. Cursor does not
  document context injection for this hook. The always-applied rule requires
  `memlin_resolve_task` automatically before answering or working when no fresh
  bundle is present, including the first prompt of a new chat. The rep does
  not need to mention Memlin or repeat the question. A session status note
  must never suppress that retrieval.
- **`afterFileEdit`** — pushes an edited plan file back to Memlin.
- **Full agent lifecycle telemetry** — session start/end, successful and failed
  tool calls, shell and MCP execution, file reads/edits, compaction, responses,
  and response-thinking timing.
- **`subagentStart` / `subagentStop`** — correlated parent/subagent sessions,
  including model, effort/context settings, parallel-worker state, duration,
  message/tool counts, status, and modified paths.
- Telemetry is durably queued, idempotently batched, and privacy-safe: Memlin
  sends only a bounded subagent task label for "what is running" and does not
  send parent prompts, responses, tool inputs/outputs, shell commands, or
  chain-of-thought text through the activity stream.
- **`stop`** — heartbeat plus the debounced session scribe / turn-level
  memory extraction, via the shared handler in `@memlin/plugin-core`.

## Install

Install Memlin Companion, sign in, then open **Companion → Integrations →
Cursor** and choose **Install**. Turn on **Install updates automatically** for
Cursor if you want Companion to apply verified releases from the signed
catalog. Companion also owns supported older-install migration and removal.
When activation requires it, Companion prompts you to restart Cursor.

If Companion cannot prove a safe single Cursor owner, it leaves the existing
files unchanged and reports that ownership is unresolved. Do not move, delete,
disable, or replace Cursor plugin files yourself.

**Full guide:** https://memlin.ai/docs/plugin-install-guide

### Maintainer-only local bundle testing

This is a development workflow, not an end-user lifecycle fallback.
After `pnpm build:cursor-plugin`, inspect `cursor-plugin-out/` and use the
repository's `pnpm link:cursor-plugin` task on a disposable test profile. The
required manifest is `.cursor-plugin/plugin.json`. End users must use Companion
so ownership, signatures, rollback, sign-in, and updates stay coordinated.
Build the immutable artifact with `pnpm package:cursor-plugin`.

## MCP authentication

The `memlin` MCP server runs as a **local stdio process** bundled with the
plugin. It shares the rotating credential established by Memlin Companion and
refreshes it automatically on each tool call — the same identity used by hooks
and slash commands.

One Companion sign-in covers the normal Cursor integration. The bundled local
server is the only MCP owner in that workflow; do not add a second hosted MCP
server alongside it.

## Cursor CLI memory permissions

Run `/memlin-doctor` in a linked project to check the connection, memory search
and opening a note. Cursor can allow `memlin_status` while blocking the other
reads. A CLI run can exit successfully even when Cursor denied an individual
call. Check the tool results before relying on the answer.

If Cursor reports a permission denial, review the named read in Cursor with
your administrator if needed. For unattended CLI use, approve only the reads
you intend to allow for that project. For example, if Cursor identifies the
installed provider as `plugin-memlin-memlin`, the exact tool rule for opening
a document is `Mcp(plugin-memlin-memlin:memlin_get_document)`. Resolution
(`memlin_resolve_task`) and lookup (`memlin_search_memory`, `memlin_search`
or `memlin_read_memory`) each have their own rule. Keep existing denials,
team policies and write approvals in place. Avoid wildcard access.

Retry the check in a fresh CLI session. A search can succeed with zero hits,
in which case opening a note remains untested. Companion-managed tasks use
a separate task-specific connection and do not require a global CLI grant.
