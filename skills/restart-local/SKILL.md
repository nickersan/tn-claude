---
name: restart-local
description: Restart the parts of a tn-layer project running locally that the user names - platform services (rebuilt from their checkouts), the web or Expo dev server, or everything. Use when the user says to restart something locally, pick up a change in a service, or reload the web or mobile app.
---

Restart what the user names, and nothing else. The project's `docs/running-locally.md` (in its `*-platform` repo) holds the commands;
read its "Restarting part of it" section and follow it.

**Input**: what to restart, as the user says it - any mix of:
- **platform services**, by deployment name or a recognisable short form ("bff" → the project's BFF deployment, "spot" → its spot
  service; `kubectl get deploy -n <namespace>` lists the names). Match loosely, but if a word matches more than one, or none, ask;
- **"web"** or **"mobile"** / **"expo"**: the dev server running in its Terminal tab;
- **"platform"** or **"all"**: every platform service; "everything" is that plus web and mobile;
- **"no build"** anywhere: roll the platform services without rebuilding their images.

With no input, ask what to restart, offering the platform's deployments and the running dev tabs.

## Steps

1. **Platform services.** Run the doc's restart script with the deployment names (and `NO_BUILD=1` for "no build") in the background,
   output in the session scratchpad. A rebuild of several images can take minutes: arm a progress Monitor (x of y rebuilt, then rolled,
   with the time), announcing the start. Say that images are built from the **main checkouts**, so a change still in a worktree is not in
   them; if the user means a worktree's back-end change, say how the doc says to get it in and stop.
2. **Web / mobile.** `list_terminal_tabs` to find the tab ("web ..." or "expo ..."); `read_terminal` it for the command it runs. Stop it
   (`stop_terminal_tab`, `close: true`) and start the same command again with `run_in_terminal`, same `cwd` and title. For Expo keep
   `--clear`. If there is no such tab, it isn't running: start it as `start-local` does, and say so.
3. **Hand over** as `start-local` does for whatever restarted: the web URL, and for Expo the linked tab with its QR code and the
   `exp://` address (a new Metro needs the phone to reload, not a new scan, unless its address changed). For platform services, say each
   is ready, or show the failing rollout.

## Guardrails

- Restart only what was named. Never stop the platform as a way of restarting part of it.
- Restarting `postgres` keeps its data; never delete a volume or purge to restart.
