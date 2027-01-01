## Why

Requested by OKAY AT (`okayat-platform`, `identity/closed-beta`), while writing its privacy policy. A token is generated for every address
that tries to sign in, those turned away included, so that the limits don't tell who is let in. An owner's expired token and generate
requests were only cleared when the same owner asked again, so the address of someone who tried once was kept for good, while the email
they get says it is deleted.

## What Changes

- Expired tokens, and generate requests the limit no longer counts, are deleted on a schedule: hourly by default.
- Nothing changes for a caller: an expired token already never verified, and was already reported as expired once gone.

## Capabilities

### New Capabilities
- none

### Modified Capabilities
- `tn-temporary-token-service`: an owner is not kept once nothing needs it.

## Impact

- `tn-temporary-token-service`: a scheduled purge, with `tn.temporary-token-service.purge.interval` and `.enabled`. No migration.
- The first purge also clears what has built up so far.
