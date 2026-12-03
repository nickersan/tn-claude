---
name: passcodes-local
description: Follow the sign-in passcodes a tn-layer project sends while running locally (logged, not emailed or texted), showing each one's email or phone number, passcode and expiry, in a Terminal tab. Use when the user asks for their passcode, the login code, or to tail or watch passcodes.
---

Locally a project's notification service has no email or SMS provider, so it logs what it would send. The project's
`docs/running-locally.md` (in its `*-platform` repo) names the script that turns those lines into one per passcode; read its
"Passcodes" section and follow it.

**Input** (optional): how far back to start ("last 2 hours"; default the doc's), another namespace (an acceptance run's).

## Steps

1. **If a passcodes tab is already open** (`list_terminal_tabs`, titled "passcodes"), read it rather than opening another.
2. **Otherwise run the doc's passcodes command in a Terminal tab** (`run_in_terminal`, title "passcodes", `cwd` as the doc says), and
   `read_terminal` it with a short wait.
3. **Answer with the latest passcode** for the user's own address if it is there (the email or number they sign in with), its time and
   when it expires, and link the tab (`[passcodes](#terminal/<tab_id>)`), which keeps showing new ones. If none has been sent yet, say so:
   the tab will show it when they ask for one.

These are passcodes for the user's own local test accounts, which they asked for: show them. Never use one to sign in yourself.
