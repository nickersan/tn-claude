# Proposal

## Why
okayat-platform's `third-party-oauth` change (archived 2026-12-05) left two tn-auth-service follow-ups from its review, now taken up by
okayat-platform's `oauth-hardening`:
- **Revoking is not tied to a client.** `revoke-tokens` ends the session of any refresh token it is given. A project's revocation endpoint
  (RFC 7009) must check that the token was issued to the client asking, and has no way to.
- **Authorization request ids cannot be followed in the logs.** The log mask hides any run of 43 or more token characters, which takes in
  the request ids (32 random bytes, base64url). The start and deny lines show `****`, so a request cannot be traced. The mask is right to
  hide the id itself: with it, a signed-in person could approve someone else's request with their own account.

## What Changes
- **`revoke-tokens` takes an optional `clientId`.** When it is given, the refresh token must have been issued to a session of that client
  (its `client_id` claim), or the request is rejected and no session ends. Without it, revoking works as today.
- **Authorization request ids are logged by fingerprint.** Every log line that names an authorization request carries
  `authorizationRequestRef`: the first 12 characters of the unpadded base64url SHA-256 of the id. The id itself stays out of the logs.

## Impact
- **tn-auth-service:** `RevokeTokensRequest` gains an optional `clientId`; contracts for revoking with a matching and a different client;
  log lines for start, approve, deny and code exchange. Minor release, backward compatible.
- **Consumers:** okayat-bff passes the client id from `/oauth/revoke`. Callers that don't pass one see no change.
