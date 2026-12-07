---
name: logs-local
description: Tail the logs of a tn-layer project running locally - everything, or filtered by service, level, member, action or time - in a Terminal tab. Use when the user says to tail, follow, watch or show the logs locally, or asks what a service is logging or why something failed locally.
---

The project's `docs/running-locally.md` (in its `*-platform` repo) names the script that follows every component's lines and its filters;
read its "Logs" section and follow it.

**Input** (optional), in the user's words, turned into the script's filters:
- a service, loosely ("bff", "spot") → its deployment name; ask if a word matches several or none;
- a level ("errors", "warnings and up") → the lowest level to show;
- a member or session id, an action (trace) id;
- an OAuth authorization request (a consent URL, or its request id) → its `authorizationRequestRef`, as below;
- how far back ("last 10 minutes") → where to start; default from now on.

## Steps

1. **The script's needs.** If it needs a tool that isn't installed (the doc says which, and how to install it), say so and ask before
   installing anything; offer the doc's alternative if it has one. Don't start a tab that will only fail.
2. **Run it in a Terminal tab** (`run_in_terminal`, title "logs" plus the filters, e.g. "logs bff warn", `cwd` as the doc says) with
   the filters. One tab per filter set: with the same filters already open, point to that tab instead.
3. **`read_terminal`** it with a short wait, so it is known to be following, and link it (`[logs bff warn](#terminal/<tab_id>)`). If the
   user asked a question about the logs (why did X fail), read further and answer it from what the lines say, quoting the relevant ones.

Stopping is the user's Ctrl-C in the tab, or `stop_terminal_tab` when they ask.

## Following an authorization request

tn-auth-service never logs an authorization request's id: holding it is enough to approve the request, so it is masked (`****`)
wherever it would appear. Every line about the request (started, read, approved, denied, not open and why, code exchanged or replayed)
carries `authorizationRequestRef` instead: the first 12 characters of the unpadded base64url SHA-256 of the id. To follow a request,
take the id from the consent page's URL and turn it into the ref, then search or filter the lines for it:

```powershell
$id = '<request id>'; [Convert]::ToBase64String([Security.Cryptography.SHA256]::Create().ComputeHash([Text.Encoding]::UTF8.GetBytes($id))).TrimEnd('=').Replace('+','-').Replace('/','_').Substring(0,12)
```

Never put the id itself in a filter, a tab title or a reply; the ref is safe to show.
