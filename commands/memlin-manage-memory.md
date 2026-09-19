Let Memlin manage your memory: run `memlin manage-memory` in the terminal. Once
Memlin captures and resolves your memory, the editor's built-in native
auto-memory is a redundant, machine-bound silo that loads an unranked blob into
context every session — this hands it to Memlin.

This NEVER touches Memlin — Memlin stays on as your single store. Run
`memlin manage-memory --status` to see the current state first, or
`memlin manage-memory --revert` to hand memory back to the editor. Everything
Memlin stores is fully exportable (`memlin pull`, or Settings → Export memory).

Your existing memory files are never deleted. Plain `manage-memory` moves no
files at all — it only turns the editor's native auto-memory off. Adding
`--archive` also ingests those files into Memlin and files them away, and
before it moves anything it writes a hash-verified copy of every file to
`~/.config/memlin/backups/native-memory` (set `MEMLIN_NATIVE_MEMORY_BACKUP_ROOT`
to put backups somewhere else). If that backup can't be written, nothing is
moved and native auto-memory stays on.
