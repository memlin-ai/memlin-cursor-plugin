Memlin private mode: `/memlin-private` (on), `/memlin-private read-only`, `/memlin-private off`,
`/memlin-private status`. Private: Memlin context still loads but nothing from this session is
saved — no scribe capture, plan sync, activity or audit. Read-only: context loads and the team
still sees the work, but nothing changes team memory — no capture and no saved memories, skills or
decisions. Either ends with the session.

The Memlin prompt hook applies the toggle before you see this and adds a one-line private-mode
notice to your context. Relay that notice to the user in one line. If no notice is present, tell
the user to use the capture-mode switch in Memlin (sidebar or Settings → Private mode) or the
Companion tray instead. While private mode is on, do not call Memlin write tools; while read-only is
on, do not call tools that change memory (`memlin_write_memory`, `memlin_capture_session`, …).
