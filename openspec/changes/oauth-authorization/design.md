## Context

See proposal.md. The requesting change is okayat-platform `third-party-oauth`. Its design.md has the whole flow and why the project's BFF,
not tn-auth-service, faces the internet. In short:
- tn-auth-service stays internal;
- the BFF publishes the authorization server's metadata and endpoints, signs the member in, shows consent, and calls the actions here.

Today:
- **tn-auth-service** issues a token pair for any subject (`generate-tokens`), with optional roles. It rotates refresh tokens on a `session`
  row with a grace period, and revokes by token, by "others" or "all". Tokens are RS256 with `iss`, `sub`, `jti`, `iat`, `exp`, `token_use`
  and `roles`. There is no `kid`, `aud`, `scope` or `client_id`.
- **tn-service's `AccessTokenVerifier`** is built from a static public key and an issuer. It requires `token_use=access`, and reads the
  subject and `roles`. It does not check an audience.

## Goals / Non-Goals

**Goals:**
- The OAuth 2.1 authorization-code and PKCE mechanics for public clients, generic and project-free:
  - clients identified by Client ID Metadata Documents;
  - codes bound to everything a code must be bound to (RFC 6749, RFC 7636, RFC 8707);
  - client-bound sessions that reuse today's rotation and revocation.
- Verification that a project can point at any standards-conforming authorization server by configuration.

**Non-Goals:**
- Public HTTP endpoints, authorization server metadata, the token endpoint's wire format, consent, scope vocabulary, client allow-lists,
  and resource lists. Those belong to the project.
- Dynamic Client Registration, confidential clients, other grants, token exchange (RFC 8693), and per-client token lifetimes.

## Decisions

### 1. Internal actions, a project faces the internet
The new actions sit beside the existing ones under `/v1/actions`, called by a project's BFF only:
- `start-authorization`
- `approve-authorization`, `deny-authorization`
- `exchange-code`
- `list-clients`, `revoke-client`
- the JWKS (`/v1/keys`), which the BFF republishes as its `jwks_uri`

The refresh action gains an optional `client_id` that must match the session's. tn-auth-service trusts its caller for the subject and the
approved scopes, as `generate-tokens` already trusts it for the subject and roles. That is why it must never be reachable from outside, a
rule the project's deployment enforces.

Rejected: tn-auth-service serving `/oauth/authorize` and `/oauth/token` itself. It has no sign-in or consent of its own, and making it
public puts `generate-tokens` one routing rule from the internet.

### 2. Client metadata documents, resolved here
Resolving a client is generic OAuth, so it lives here rather than in each project. It is:
- HTTPS only;
- the host resolved first and refused if private, loopback, link-local or in the configured cluster ranges, then connected to by that
  resolved address (so a DNS change between check and fetch cannot redirect it);
- no redirects followed;
- a 5-second timeout and a 5 KB limit;
- the document's `client_id` must equal the URL, `redirect_uris` must be present, and `client_name` is used if given (otherwise the host);
- cached by `Cache-Control`, at most 24 hours.

`tn.auth-service.client-metadata.plain-http-hosts` lists hosts that may be fetched over HTTP from any address, for local and acceptance
environments. It is empty by default.

### 3. Requests and codes are rows, codes are stored hashed
- **`authorization_request`:** a TSID id, plus a separate random handle given to the caller (unguessable, 128 bits or more), client id,
  client name, redirect URI, challenge, requested scopes, resource, expiry (10 minutes) and state (open, approved, denied).
- **`authorization_code`:** the SHA-256 of a random code, request fields, subject, approved scopes, expiry (60 seconds), used-at, and the
  session id it produced.

Expired rows are removed as expired sessions are today. A code is returned once and never stored in the clear.

### 4. Client sessions reuse `session`
`session` gains nullable `client_id`, `scopes` and `audience`. `generate-tokens` fills `audience` and `client_id` when given, and
`exchange-code` fills all three. The access tokens of any session carry whichever are set: `client_id`, `scope` (space-separated, RFC 9068)
and `aud`. The refresh token carries `client_id`.

A session started by `exchange-code` never has roles, because `approve-authorization` takes none.

Rotation, the grace period, `revoke-other-tokens` and `revoke-all-tokens` are unchanged and apply to client sessions too.
`list-clients` groups a subject's live sessions that have a client id. `revoke-client` deletes them.

**A client session remembers the session it was approved from.** `approve-authorization` takes the approving session's refresh token
(current, or previous within the grace period, the same naming rule `revoke-other-tokens` uses). It is stored as `session.approved_by`, a
nullable reference with no cascade at the database level. `revoke` then ends the presented session and every session it approved, in one
transaction.

The requesting project asked for this: its "sign out of this device" also disconnects the apps approved from that sign-in. Ending a session
any other way (expiry, rotation) leaves its clients alone, because a sign-in that simply lapses is not a sign-out.

Rejected: a `sid` claim on access tokens, so approval could name the session without the refresh token. It is more standard, but it changes
every access token, for one action.

### 5. Keys with ids
The existing RSA key pair gets a key id, derived from the key (its RFC 7638 thumbprint), put in every token's header as `kid` and published
in the JWKS. Rotation is out of scope, but the `kid` and the verifier's refetch on an unknown `kid` make it possible later without a
coordinated deploy.

### 6. The verifier is configured, not built in code
`AccessTokenVerifier` keeps `(publicKey, issuer)` and gains a factory from a properties record:
- `issuer`;
- `jwks-uri`, or `public-key`, or neither (then discovery: `<issuer>/.well-known/oauth-authorization-server`, falling back to
  `openid-configuration`);
- `audiences`;
- `member-claim` (default `sub`) and `roles-claim` (default `roles`).

A service asks for it explicitly. Nothing is auto-configured, per the "A service creates its own verifier" requirement.

- **Keys:** a key set is cached and refetched when a token's `kid` is unknown, at most once every 30 seconds so a flood of bad `kid`s can't
  hammer the issuer. It may use Nimbus JOSE's remote key source.
- **Claims:** a single `claims(token)` call returns the member, roles, scopes, client id and audiences, so a request parses its token once.
  The existing `subject`/`roles`/`hasRole` methods stay.
- **`token_use`:** checked only when present. tn refresh tokens are still refused, and a hosted provider's access tokens, which have no
  `token_use`, are accepted.
- **Logging:** `user.id` baggage is set from the member claim rather than always from `sub`, so it stays the project's member id after a swap.

Rejected: Spring Security's resource-server auto-configuration. It brings a filter chain into every service, and the verifier is called
explicitly today.

## Risks / Trade-offs
- **Server-side request forgery** through client documents: the address checks, the connect-by-resolved-address rule, no redirects and the
  limits. Each has a named test.
- **The contract grows:** `generate-tokens` callers may now set `aud` and `client_id`. Like the subject, they are trusted inputs from an
  internal caller.
- **Discovery failure at startup** (the issuer is unreachable): the verifier starts, and refuses tokens until it can fetch keys, rather than
  failing the service's readiness. A `public-key` or `jwks-uri` avoids discovery entirely.

## Migration Plan
1. tn-service minor: new factory and claims. Nothing changes for existing callers.
2. tn-auth-service minor:
   - a migration adds nullable columns and the two tables;
   - `kid` appears on new tokens (old tokens without it still verify against the static key, and against a key set with a single key);
   - the new actions are unused until a project calls them.

## Open Questions
- None blocking. Per-client token lifetimes and key rotation are left for a later change if a project needs them.
