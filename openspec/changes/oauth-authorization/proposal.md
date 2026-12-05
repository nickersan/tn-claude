# Proposal

## Why
okayat-platform's `third-party-oauth` change (2026-12-05) makes OKAY AT an OAuth 2.1 authorization server for third-party apps, first of
all MCP clients such as Claude. The project's BFF owns the public endpoints, sign-in and consent. It needs tn-auth-service to do the
generic OAuth mechanics behind them:
- authorization requests and codes bound to PKCE;
- sessions that belong to a client and carry its scopes and audience;
- listing and revoking a subject's sessions by client;
- publishing its signing keys.

It also needs tn-service's verifier to accept tokens by standard means only (issuer, published keys, audience, standard claims). The project
may later swap tn-auth-service for a hosted authorization server (Auth0, Okta), and that must be a configuration change for every service
that verifies tokens.

## What Changes
- **tn-auth-service: authorization requests.** It resolves and checks a client from its Client ID Metadata Document (the `client_id` is an
  HTTPS URL), checks the redirect URI, requires a PKCE `S256` challenge, and holds the request for a short time under an unguessable id.
- **tn-auth-service: approval and code exchange.** Approving a request for a subject, with the scopes the caller says were approved, gives
  a single-use code. Exchanging the code with the matching verifier starts a session bound to that client, those scopes and the requested
  resource. A code presented twice ends the session it started.
- **tn-auth-service: client sessions.** Their access tokens carry `client_id`, `scope` and `aud`, and never `roles`. Refresh is accepted
  only from the same client.
- **tn-auth-service: a client session remembers the session that approved it.** Revoking a session by its refresh token also ends the
  client sessions it approved, so the project's "sign out of this device" takes the apps connected from it.
- **tn-auth-service: listing and revoking by client.** It lists a subject's clients (sessions grouped by client) and revokes a subject's
  sessions of one client.
- **tn-auth-service: optional `audience` and `client_id` on `generate-tokens`,** so a project's own sessions carry them too. **BREAKING
  (contract only):** the caller-supplied claims grow from "roles only" to roles, audience and client id. Every new input is optional, and
  omitting them issues exactly what is issued today.
- **tn-auth-service: a JWKS endpoint** publishing the public signing key with a key id. Tokens carry that `kid`.
- **tn-service: the verifier becomes standards-based and configurable.**
  - Issuer, keys from a JWKS URI or the issuer's metadata (with today's static key still allowed), and accepted audiences.
  - `scope` as a string or a list, and the client id from `client_id`, `azp` or `cid`.
  - Configurable claim names for the member and the roles.
  - `token_use` is checked only when present.
  - Today's constructor and behaviour are unchanged for a service that configures nothing new.

## Capabilities

### New Capabilities

### Modified Capabilities
- `tn-auth-service`: what a caller may supply (audience and client id as well as roles); authorization requests, approvals and codes;
  sessions bound to a client; listing and revoking by client; published keys.
- `tn-service`: how an access token is verified (published keys, audience, optional `token_use`) and what can be read from it (scopes,
  client id, configurable member and roles claims).

## Impact
- **tn-auth-service:** new tables (authorization requests, codes) and nullable columns on `session` (client id, scopes, audience); new
  internal actions; outbound HTTPS to fetch client metadata documents; a minor version. Its existing actions and tokens are unchanged for
  callers that send nothing new.
- **tn-service:** a minor version. The verifier's existing constructor keeps working.
- **Consumers:** okayat (`third-party-oauth`): okayat-bff and okayat-admin-bff first, and the domain services in a later mechanical change.
- **Not in tn:** the public OAuth endpoints, authorization server metadata, sign-in, consent, scope vocabulary, which clients are allowed,
  and which resources exist. Those are the project's (okayat-bff).
