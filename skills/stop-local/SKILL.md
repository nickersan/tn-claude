---
name: stop-local
description: Stop a tn-layer project running locally - its platform and the web and Expo dev servers started by start-local - keeping its data. Use when the user says to stop local, shut the stack down, or free the machine (for an acceptance run, say).
---

Stop what `start-local` started. The project's `docs/running-locally.md` (in its `*-platform` repo) holds the commands; read its
"Stopping" section and follow it.

**Input** (optional): "purge" to remove the platform and its data as well. Purging loses the local database: confirm it with the user
first, saying so, unless they said "purge" in this message.

## Steps

1. **The dev servers.** `list_terminal_tabs`, and stop each tab this project's web and Expo servers run in (titled "web ..." and
   "expo ...", or running the doc's dev commands): `stop_terminal_tab` with `close: true`. Leave any other tab alone, and say which you
   stopped.
2. **The platform.** Run the doc's stop script (with `PURGE=1` for a purge); show its last line. It is idempotent.
3. **Report** what is stopped, that the data is kept (or gone, on a purge), and that `/tn:start-local` brings it back.
