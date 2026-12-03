---
name: start-local
description: Start a tn-layer project's platform locally with its web app and mobile app, and give the user the web URL and the Expo QR code for their phone. Use when the user says to start local, run it locally, bring the stack up, or wants to see or review a change (often a change's unreleased web and mobile worktrees) in a browser and on their phone.
---

Bring a project up on this machine so the user can use it: the platform, the web app in a browser, the mobile app on their phone.
The project's own `docs/running-locally.md`, in its spec home repo (the `*-platform` repo beside the checkouts, e.g.
`X:\Projects\okayat\okayat-platform\docs\running-locally.md`), holds every command, port and address; read it first and follow it
rather than anything remembered. If it doesn't exist, say so and stop: write one with the user before guessing.

**Input** (optional): a change name, or "main"; and/or "ide data" (or "IDE's database") to run the platform on the data the user's
IDE-run services use, where the doc offers that (it says how; otherwise say it doesn't and go on with the default). Say which data it is
on when handing over. With a change name, the web and mobile apps run from that change's worktrees
(`_worktrees/web-<change>`, `_worktrees/mobile-<change>`) where they exist, else from the main checkouts; say which for each. With no
input, use the change in flight in this conversation if there is one, else the main checkouts.

## Steps

1. **The platform.** Run the doc's start script in the background with its output in the session scratchpad, and arm a progress Monitor
   with it (deployments ready, x of y, every minute), announcing the start with the time. It is idempotent: an already running platform
   comes back at once. On failure, show the failing lines and stop.
2. **Check the checkouts.** Each one to run has its dependencies installed (`node_modules`; else the doc's install command). Say which
   branch and commit each is on.
3. **The web app and the mobile app, each in its own Terminal tab** (`run_in_terminal`, titled "web <change>" and "expo <change>", `cwd` the
   checkout), with the commands from the doc, filled in with the LAN address the start script printed. Start both once the platform is
   ready, so the first page doesn't fail on a BFF that isn't there.
4. **Read the tabs** (`read_terminal` with a wait) until the web server says where it serves and Expo prints its QR code; on an error, show
   it and stop that one.
5. **Hand over:**
   - the web URL, as a link, and the platform's own web app URL beside it if they differ (the image is the main checkout, as last built);
   - the Expo QR: link the Expo Terminal tab (`[expo <change>](#terminal/<tab_id>)`), where the code is drawn, and give the `exp://`
     address, which Expo Go also opens if typed;
   - which data it runs on, and how to sign in (where the passcodes are) and the admin console URL;
   - that `/tn:passcodes-local` shows sign-in passcodes, `/tn:logs-local [filters]` tails the logs, `/tn:restart-local <what>` restarts
     part of it and `/tn:stop-local` stops it.
   Open the web URL in the built-in browser (`preview_start` with `url`) so it is there to look at.

## Guardrails

- Never rebuild images unless the user asks or one is missing; the start script decides. A rebuild is from the main checkouts.
- Don't stop or replace a server the user already has running on a port; read it, and say so.
- Leave the platform and the tabs running when done; stopping is the user's call.
