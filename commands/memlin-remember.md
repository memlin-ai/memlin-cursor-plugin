Save a one-line durable memory with zero ceremony: run
`memlin remember <text>` in the terminal, passing the user's text through
verbatim (e.g. `memlin remember our database is RLS; include RLS
instructions when updating a stored procedure or table`).

The text routes through the server-side scribe dedup — a repeated fact
corroborates the existing memory instead of duplicating it — and lands as a
provenance-verified user directive: scoped to the project this workspace is
linked to, active immediately, with supersede power over the stale fact it
corrects. Unlinked workspaces fall back to team scope.

Flags: `--team` saves workspace-wide instead of on the project,
`--skill` saves an agent procedure instead of a memory, `--title "<t>"`
overrides the derived title, `--type <fact|preference|reference|correction>`
sets the memory type. The command prints the resulting document id/version
and whether dedup merged it into an existing doc.

Not part of Memlin Light: on a Light account `memlin remember` prints that and
saves nothing. Relay that message and point the user to "Add a note" in
Memlin Light instead of retrying.
