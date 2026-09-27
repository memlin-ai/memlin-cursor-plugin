Memlin private mode: `/memlin-private` (on), `/memlin-private off`, `/memlin-private status`.
While it is on, Memlin context still loads but nothing from this session is saved — no scribe
capture, plan sync, activity or audit. It ends with the session.

The Memlin prompt hook applies the toggle before you see this and adds a one-line private-mode
notice to your context. Relay that notice to the user in one line. If no notice is present, tell
the user to use the **Private** switch in Memlin (sidebar or Settings → Private mode) or the
Private mode checkbox in the Companion tray instead. While private mode is on, do not call Memlin
write tools (`memlin_write_memory`, `memlin_capture_session`, …) unless the user explicitly asks.
