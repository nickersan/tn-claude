# Proposal

## Why
tn-notification-service has only stub channels, which log each message, passcodes included. No project can let anyone sign in where that
is not acceptable. OKAY AT needs email from Amazon SES for its closed beta (18 January 2027); its account is still in SES's sandbox.

## What Changes
- **An SES email channel**, through the SES API v2 over HTTPS with the default AWS credentials, so no key is configured. Plain text. The
  sender, reply-to, default subject and footer are the deploying project's settings; nothing of a project's is in the code.
- **The email channel must be chosen.** The service does not start without `ses` or `log`. **This breaks a deployment that sets nothing**,
  on purpose: a forgotten setting must stop email, not write passcodes to a log. SMS has no provider, so phone numbers are refused unless
  the logging channel is chosen for them.
- **An optional `subject`** on `send-notification`.
- **A refused message is told apart from a failed one.** The provider refusing this message is a 422; the provider being unreachable, slow
  or unwell stays a 502. Callers' circuit breakers count every 5xx, so one bad address answered 502 could stop email for everyone.
- **Every failed send is logged once at ERROR,** for alerting, with a reason code and never the provider's text, which can hold the address.

## Impact
- **tn-notification-service:** the above, with contracts for a subject and for a refusal. Existing requests still work.
- **Deployers:** choose a channel before taking the release. `okayat-kustomize` chooses `log` for its local and acceptance overlays first.
- **standards/logging:** none changed; ERROR here is a decision of this service, since a send that fails is what alerts are made from.
- Consumer side: okayat-platform's `real-email`.

## Out of scope
HTML, SMS, a reply-to per type of email, a capture inbox, handling bounces in code.
