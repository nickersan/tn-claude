# tn-auth-service Specification

## Purpose
Issues and refreshes the JWT access/refresh token pair that identifies a
session throughout a system, for an opaque subject id — so any project can
obtain and refresh a session without implementing token issuance itself. This
service has no concept of an identifier, an account, or a user: it does not
resolve, store, or interpret what the subject id means, and it accepts no
other claim from a caller than opaque roles, an audience and a client id — every claim beyond those
(issuer, issued-at, expiration, a fresh token id, the key id) is this service's own to add. Resolving an
identifier (email, phone) to a stable id is entirely another service's
responsibility — today, `tn-user-service`'s (see that capability's Purpose).
A system's login flow composes both: resolve the identifier via
`tn-user-service` first, then mint a session via this service.

It also holds the OAuth 2.1 authorization-code mechanics a project's BFF composes into an authorization server for public clients
(`okayat` third-party-oauth, 2026-12-05): clients named by Client ID Metadata Documents, held authorization requests, single-use codes
bound to PKCE, and sessions bound to a client, with its scopes and audience and never roles. It stays internal: the project's BFF owns the
public endpoints and metadata, signs the member in, decides which scopes and resources it offers, and refuses deleted members. That keeps
this service free of any project's notion of a member, and keeps the part a hosted authorization server (Auth0, Okta) would replace small
and in one place. Spring Authorization Server was rejected: it assumes it owns login and keeps its own client store.

## Requirements

### Requirement: Issue a session for a given subject id
The system SHALL mint a JWT access token and a JWT refresh token for a given
subject id. The issued tokens' subject SHALL be that id.

#### Scenario: Session issued for a subject id
- **WHEN** a caller requests a token pair for a subject id
- **THEN** the system returns a valid access/refresh token pair whose subject
  is that id

### Requirement: This service does not resolve, store, or interpret identifiers
The system SHALL NOT look up, validate, or persist any identifier, account, or
user record. The subject id a caller supplies is opaque to this service — it
neither creates nor resolves it.

#### Scenario: An unrecognised id is accepted at face value
- **WHEN** a caller requests a token pair for a subject id this service has
  never seen before
- **THEN** the system mints a valid token pair for it without attempting to
  look up, validate, or create any record for that id beyond what is needed to
  manage the resulting session

### Requirement: The system accepts only roles, an audience and a client id from the caller
The system SHALL accept only a subject id and, optionally, roles, an audience and a client id from the caller when issuing a session; every
other claim in the issued tokens is this service's own to determine, not the caller's. A caller that supplies none of the optional inputs
SHALL get the same tokens as before they existed.

#### Scenario: A caller cannot influence any claim beyond the subject and roles
- **WHEN** a caller requests a token pair for a subject id
- **THEN** the issued tokens carry only this service's own claims (issuer, issued-at, expiration, a token id, and the token type) alongside
  that subject and any roles, audience and client id the caller gave - nothing else the caller supplied

#### Scenario: An audience and client id are carried through refresh
- **WHEN** a caller issues a session with an audience and a client id, and it is refreshed
- **THEN** every access token of the session has that `aud` and `client_id`, and the refresh token has no `aud`

#### Scenario: Nothing new asked, nothing new issued
- **WHEN** a caller issues a session with no audience and no client id
- **THEN** its access tokens have no `aud` and no `client_id`

### Requirement: A session can carry roles, in its access tokens only
The system SHALL accept, when issuing a session, an optional list of roles (what the subject is, opaque to this service as the subject id
is) and SHALL put them in the `roles` claim of every access token it issues for that session, including after every refresh, without asking
anyone. The refresh token SHALL NOT carry them. A blank role, or one with whitespace in it, SHALL be refused (400) and no session issued.

#### Scenario: Roles are in the access token and not the refresh token
- **WHEN** a caller requests a token pair for a subject id with the role
  `system-administrator`
- **THEN** the access token's `roles` claim is `["system-administrator"]` and the
  refresh token has no `roles` claim

#### Scenario: A refresh keeps the roles
- **WHEN** a session issued with roles is refreshed, including a retry within the
  grace period
- **THEN** the new access token carries the same roles

#### Scenario: No roles, no claim
- **WHEN** a caller requests a token pair with no roles or an empty list
- **THEN** the access token has no `roles` claim

#### Scenario: Each session has its own roles
- **WHEN** a subject signs in twice, once with roles and once without
- **THEN** refreshing each gives access tokens with, and without, the roles

#### Scenario: A bad role is refused
- **WHEN** a caller gives a role that is blank or has whitespace in it
- **THEN** the system rejects the request and issues no session

#### Scenario: A session from before roles has none
- **WHEN** a session that existed before roles were introduced is refreshed
- **THEN** the new access token has no `roles` claim

### Requirement: Every token states whether it is an access or a refresh token
The system SHALL include a `token_use` claim in every token it issues, with the
value `access` for an access token and `refresh` for a refresh token, so that a
service verifying a token can reject the wrong kind. The claim is this service's
own; a caller cannot supply or influence it.

#### Scenario: Token pair carries both types
- **WHEN** the system issues a token pair
- **THEN** the access token's `token_use` claim is `access` and the refresh
  token's `token_use` claim is `refresh`

#### Scenario: A refreshed access token is an access token
- **WHEN** the system issues a new access token for a valid refresh token
- **THEN** the new access token's `token_use` claim is `access`

#### Scenario: Refresh rejects a token that is not a refresh token
- **WHEN** a caller presents an access token, or any validly signed token whose
  `token_use` claim is not `refresh`, as a refresh token
- **THEN** the system rejects the request and does not issue a new access token

### Requirement: Every issued token gets its own fresh token id
The system SHALL assign each issued token (access or refresh) its own freshly
generated TSID as its `jti` (JWT ID) claim, generated when that specific token
is minted. Access and refresh tokens issued together SHALL each get their own
distinct token id — they SHALL NOT share one — and a refreshed access token
SHALL get a new token id of its own, not the one carried by the refresh token
that produced it.

#### Scenario: Access and refresh tokens issued together get different token ids
- **WHEN** the system issues a token pair
- **THEN** the access token's `jti` claim and the refresh token's `jti` claim
  are different TSID values

#### Scenario: A refreshed access token gets a new token id
- **WHEN** the system issues a new access token for a valid refresh token
- **THEN** the new access token's `jti` claim is a freshly generated TSID,
  different from the refresh token's own `jti`

### Requirement: Each sign-in is its own session, refreshed until it goes unused
The system SHALL treat each issued token pair as a session of its own, so any
number of sessions for one subject can be refreshed at once. Each refresh SHALL
issue a new access token for the same subject, and a new refresh token that
replaces the one presented and starts a new refresh period. A session ends
only when its refresh token expires unused.

#### Scenario: Valid refresh token
- **WHEN** a caller presents the current refresh token of a session, and it has
  not expired
- **THEN** the system returns a new access token carrying the same subject id,
  and a new refresh token whose expiry is a full refresh period from now

#### Scenario: Another sign-in does not end a session
- **WHEN** a session's subject is issued a second session
- **THEN** the first session's refresh token can still be refreshed

#### Scenario: A session in use outlasts its first refresh period
- **WHEN** a session is refreshed within each refresh period, for longer than
  one period in total
- **THEN** each refresh succeeds

#### Scenario: A session left unused ends
- **WHEN** a caller presents a refresh token that has expired, or fails
  signature verification
- **THEN** the system rejects the request and does not issue a new access
  token

### Requirement: A replaced refresh token is accepted briefly
The system SHALL, for a short grace period after a refresh token is replaced,
answer a refresh with that token by issuing a new access token and returning the
refresh token that replaced it, without replacing it again. Afterwards it SHALL
reject that token, and the session SHALL stay refreshable with its current one.

#### Scenario: A retried refresh converges
- **WHEN** a caller presents a refresh token within the grace period after it
  was replaced
- **THEN** the system returns a new access token and the refresh token that
  replaced it

#### Scenario: A replaced token is rejected after the grace period
- **WHEN** a caller presents a replaced refresh token after the grace period
- **THEN** the system rejects it, and the session's current refresh token still
  refreshes

### Requirement: A session can be ended by its refresh token
The system SHALL end the session a refresh token belongs to when that token is
presented to revoke it, whether it is the session's current token or its
previous one, so neither can refresh again, including within the grace period. Other sessions of
the same subject SHALL be unaffected. A genuine refresh token whose session no
longer exists, or which has itself expired, SHALL be accepted and change nothing.
Anything that is not a genuine refresh token SHALL be rejected and end no session.

#### Scenario: A revoked session cannot refresh
- **WHEN** a caller revokes a session's current refresh token, or its previous
  one within the grace period, and then presents either to refresh
- **THEN** the system rejects the refresh

#### Scenario: Revoking leaves other sessions alone
- **WHEN** one of a subject's sessions is revoked
- **THEN** the subject's other sessions can still be refreshed

#### Scenario: Revoking an ended session succeeds
- **WHEN** a caller revokes a genuine refresh token whose session has already
  been revoked, purged or has expired
- **THEN** the system accepts the request and changes nothing

#### Scenario: Only a refresh token can revoke
- **WHEN** a caller presents an access token, a token that fails signature
  verification, or a malformed token to revoke a session
- **THEN** the system rejects the request and ends no session

### Requirement: A client can revoke only its own sessions
A caller MAY name a client id when revoking a refresh token; the token SHALL then be one issued to a session of that client, and any
other token, including one of a session with no client, SHALL be rejected and end no session. A project's RFC 7009 endpoint names the
calling client, so one client holding another's token cannot end its session.

#### Scenario: A client revokes its own session
- **WHEN** a caller revokes a client session's refresh token naming that session's client
- **THEN** the session ends and cannot refresh

#### Scenario: Another client cannot revoke a client's session
- **WHEN** a caller revokes a refresh token naming a client other than the session's, or naming a client for a session with no client
- **THEN** the system rejects the request and the session still refreshes

### Requirement: Revoking a session ends the clients it approved
The system SHALL end, with a revoked session, every client session that session approved. A client approved from another of the
subject's sessions SHALL be unaffected.

#### Scenario: Revoking a session ends the clients it approved
- **WHEN** a subject's session that approved a client is revoked
- **THEN** that client's session cannot refresh, and a client approved from another of the subject's sessions still can

### Requirement: A subject's other sessions can be ended, sparing one
The system SHALL end every session of a subject except the one a refresh token
belongs to, whether the token is that session's current one or its previous one
within the grace period, and SHALL return how many sessions it ended. Sessions of
other subjects SHALL be unaffected. A token that is not a genuine, unexpired
refresh token of that subject, or whose session no longer exists, SHALL be
rejected and end no session. Access tokens already issued remain valid until
they expire.

#### Scenario: Every other session ends and the named one is kept
- **WHEN** a subject has three sessions and a caller ends the others, naming one
  by its refresh token
- **THEN** the system reports 2 ended, the other two cannot refresh, and the named
  one can

#### Scenario: The token the named session just replaced still names it
- **WHEN** a caller ends the other sessions naming the token a session replaced
  within the grace period
- **THEN** that session is kept and the others end

#### Scenario: A token replaced beyond the grace period names nothing
- **WHEN** a caller ends the other sessions naming a token its session replaced longer ago
  than the grace period
- **THEN** the system rejects the request and ends no session

#### Scenario: No other sessions
- **WHEN** a subject with one session ends the others
- **THEN** the system reports 0 ended and the session can still refresh

#### Scenario: Another subject's sessions are unaffected
- **WHEN** one subject's other sessions are ended
- **THEN** sessions of other subjects can still be refreshed

#### Scenario: A token that cannot name the session to keep is rejected
- **WHEN** a caller names an access token, a malformed or expired token, a token
  whose session has ended, or a refresh token of another subject
- **THEN** the system rejects the request and ends no session

### Requirement: Every session of a subject can be ended
The system SHALL end every session of a subject, for a caller that has removed
something the sessions were issued for, and SHALL return how many sessions it
ended. Sessions of other subjects SHALL be unaffected. A request with no subject
SHALL be rejected. Access tokens already issued remain valid until they expire.

#### Scenario: Every session of the subject ends
- **WHEN** a subject has two sessions and a caller ends all of them
- **THEN** the system reports 2 ended and neither can refresh

#### Scenario: Another subject's sessions are unaffected
- **WHEN** one subject's sessions are all ended
- **THEN** sessions of other subjects can still be refreshed

#### Scenario: A subject with no sessions
- **WHEN** a caller ends all the sessions of a subject that has none
- **THEN** the system reports 0 ended

#### Scenario: A request with no subject is rejected
- **WHEN** a caller ends all sessions without naming a subject
- **THEN** the system rejects the request and ends no session

### Requirement: Expired sessions are removed
The system SHALL remove sessions whose refresh token has expired.

#### Scenario: An expired session is removed
- **WHEN** a new session is issued after another session's refresh token has
  expired
- **THEN** the expired session no longer exists and live sessions remain

### Requirement: Token/session records are separate from profile and identity data
The system SHALL NOT require or store any identifier, account, or user profile
data — that is entirely another service's responsibility (today,
`tn-user-service`'s).

#### Scenario: Session issued without profile or identity data
- **WHEN** a caller requests or refreshes a token pair
- **THEN** the system does so without requiring, storing, or returning any
  identifier, account, or profile field

### Requirement: Session records use TSID primary keys
The system SHALL assign each session record's primary key as a TSID, not a
database-sequence value, per `tn-claude/standards/java/identifiers.md`. This is
the session's own database row id, separate from the `jti` claims embedded in
the JWTs it issues.

#### Scenario: New session record gets a TSID
- **WHEN** the system issues a new session
- **THEN** the session record's primary key is a TSID value, not a
  sequence-issued one

### Requirement: Structured logging masks the token
The system SHALL log token issuance and refresh events as structured (JSON)
log entries, per `tn-claude/standards/logging/README.md`, and SHALL NOT log an
access or refresh token value unmasked. The subject id is not masked — it is
an opaque internal id, no more sensitive than any other in this layer.

#### Scenario: Session issuance is logged without leaking the token
- **WHEN** the system issues or refreshes a token pair
- **THEN** it emits a structured log entry describing the event, and that
  entry does not contain the unmasked access or refresh token value

### Requirement: A client session remembers the session that approved it
The system SHALL, when a caller approves an authorization request naming the approving session by its refresh token (current, or previous
within the grace period), record that session as the one the resulting client session was approved from. A refresh token that is not a
genuine refresh token of the request's subject, or whose session no longer exists, SHALL be refused and issue no code. A client session
SHALL outlive the approving session ending on its own, by expiry.

#### Scenario: Approving names a session of another subject
- **WHEN** a caller approves a request for one subject naming a refresh token of another
- **THEN** the system refuses it and issues no code

#### Scenario: An expired approving session leaves its client alone
- **WHEN** the session that approved a client expires unused
- **THEN** the client's session can still be refreshed

### Requirement: A client is identified by its metadata document
The system SHALL resolve a client whose id is an HTTPS URL by fetching the JSON document at that URL, and SHALL accept it only if the
document names that same URL as its `client_id` and lists redirect URIs. It SHALL fetch only from public addresses, follow no redirects, and
give up on a slow or oversized document. It MAY cache a document for its HTTP cache lifetime, up to a day. A configured list of hosts MAY be
fetched over plain HTTP from any address, for local and test environments only.

#### Scenario: A document that names another client is refused
- **WHEN** a client's document gives a `client_id` other than the URL it was fetched from
- **THEN** the system refuses the client

#### Scenario: A client on a private address is not fetched
- **WHEN** a client id's host resolves to a private, loopback, link-local or cluster address
- **THEN** the system refuses the client without fetching the document

#### Scenario: A redirect is not followed
- **WHEN** fetching a client's document answers with a redirect
- **THEN** the system refuses the client

#### Scenario: A client id that is not HTTPS is refused
- **WHEN** a client id is not an HTTPS URL and its host is not on the configured plain-HTTP list
- **THEN** the system refuses the client

### Requirement: An authorization request is checked and held briefly
The system SHALL start an authorization only for a resolved client, a redirect URI the client's document lists, and a PKCE `S256` challenge.
It SHALL hold the request (client, redirect URI, challenge, requested scopes, resource) under an unguessable id for a short time and give
back the client's name with it. A redirect URI SHALL match exactly, apart from a loopback URI's port, and SHALL NOT have a fragment.

#### Scenario: An unlisted redirect URI is refused
- **WHEN** a caller starts an authorization with a redirect URI the client's document does not list
- **THEN** the system refuses it and holds no request

#### Scenario: A plain or missing challenge is refused
- **WHEN** a caller starts an authorization with a `plain` code challenge, or none
- **THEN** the system refuses it

#### Scenario: An expired request cannot be approved
- **WHEN** a caller approves a request after it has expired
- **THEN** the system refuses it and issues no code

### Requirement: A loopback redirect may use any port
The system SHALL let the port of a plain `http` loopback redirect URI (`127.0.0.1`, `[::1]` or `localhost`) differ from the listed one, and
SHALL match a listed loopback URI without a port to any port. Scheme, host, path and query SHALL still match, and it SHALL NOT have user
info.

#### Scenario: A loopback redirect on another port is accepted
- **WHEN** a client lists `http://127.0.0.1/callback` and asks for `http://127.0.0.1:53712/callback`
- **THEN** the system accepts the redirect URI

#### Scenario: A localhost redirect on another port is accepted
- **WHEN** a client lists `http://localhost/callback` and asks for `http://localhost:53712/callback`
- **THEN** the system accepts the redirect URI

#### Scenario: A loopback redirect with another path is refused
- **WHEN** a client lists `http://localhost/callback` and asks for `http://localhost:53712/other`
- **THEN** the system refuses it and holds no request

#### Scenario: An HTTPS localhost redirect on another port is refused
- **WHEN** a client lists `https://localhost/callback` and asks for `https://localhost:53712/callback`
- **THEN** the system refuses it and holds no request

### Requirement: Approving a request gives a single-use code
The system SHALL, when a caller approves a held request for a subject with the scopes it says were approved, issue a code bound to the
client, redirect URI, challenge, resource, subject and those scopes, valid once and for a short time, and end the request. Approved scopes
SHALL be among those requested. Denying a request SHALL end it without a code.

#### Scenario: Approving more than was asked is refused
- **WHEN** a caller approves a request with a scope it did not ask for
- **THEN** the system refuses it and issues no code

#### Scenario: A request is approved once
- **WHEN** a caller approves a request that was already approved or denied
- **THEN** the system refuses it and issues no code

### Requirement: A code is exchanged once, by its client, with its verifier
The system SHALL exchange a code for a token pair only when it is presented by the client it was issued to, with its redirect URI and
resource and a verifier that matches its challenge, before it expires, and only once. The tokens SHALL start a session of that client. A
code presented a second time SHALL be refused and SHALL end the session it started.

#### Scenario: A wrong verifier is refused
- **WHEN** a code is exchanged with a verifier that does not match its challenge
- **THEN** the system refuses it and issues no tokens

#### Scenario: Another client's code is refused
- **WHEN** a code is exchanged by a client other than the one it was issued to
- **THEN** the system refuses it

#### Scenario: A reused code ends its session
- **WHEN** a code that was already exchanged is exchanged again
- **THEN** the system refuses it, and the session its first exchange started can no longer be refreshed

#### Scenario: An expired code is refused
- **WHEN** a code is exchanged after it has expired
- **THEN** the system refuses it

### Requirement: A client's session is the client's alone
The access tokens of a session started from a code SHALL carry the client's `client_id`, the approved `scope` (space-separated) and the
resource as `aud`, through every refresh, and SHALL NOT carry `roles`. Its refresh tokens SHALL carry the `client_id`. A refresh SHALL be
accepted only from the session's own client.

#### Scenario: A client's tokens say who and what
- **WHEN** a client exchanges a code approved for the scopes `a b`
- **THEN** the access token has its `client_id`, `scope` `a b` and the resource as `aud`, and no `roles`

#### Scenario: Another client cannot refresh
- **WHEN** a refresh token of one client's session is presented by another client
- **THEN** the system refuses it

### Requirement: Sign-in sessions without an audience or client id gain the configured defaults
The system SHALL, when a default audience or client id is configured, give them at refresh to a sign-in session that has neither and
was not started from a code, and keep them on the session, so its tokens carry them from then on. A client's session, or one with its own
audience or client id, SHALL be left as it is. With no defaults configured, nothing SHALL change.

#### Scenario: A sign-in session gains the defaults at refresh
- **WHEN** defaults are configured and a sign-in session issued with no audience and no client id is refreshed
- **THEN** that access token and every later one has the default `aud` and `client_id`, and the refresh tokens have the `client_id`

#### Scenario: A client's session keeps its own values
- **WHEN** defaults are configured and a session started from a code is refreshed
- **THEN** its tokens keep the client's `client_id` and the resource as `aud`

#### Scenario: No defaults, no change
- **WHEN** no defaults are configured and a sign-in session with no audience and no client id is refreshed
- **THEN** its access tokens have no `aud` and no `client_id`

### Requirement: A subject's clients can be listed and revoked
The system SHALL list a subject's clients: each client id with a live session of theirs, its name, the scopes and when it was first
connected. It SHALL end every session of a subject with one client on request and say how many ended. Ending a subject's other sessions,
or all of them, SHALL end client sessions too.

#### Scenario: A connected client is listed
- **WHEN** a subject has a session started from a code
- **THEN** the subject's clients list it with its scopes and when it was connected

#### Scenario: Revoking a client stops its refresh
- **WHEN** a subject's sessions with one client are revoked
- **THEN** that client's refresh tokens are refused, other sessions of the subject still refresh, and the client is no longer listed

#### Scenario: Ending other sessions ends client sessions
- **WHEN** a subject with a client session ends their other sessions
- **THEN** the client's refresh token is refused

### Requirement: The signing keys are published
The system SHALL publish its public signing keys as a JSON Web Key Set, each with a key id, and SHALL put the key id in the header of every
token it signs.

#### Scenario: A token's key is in the published set
- **WHEN** the system issues a token
- **THEN** its header's `kid` names a key in the published set that verifies it

### Requirement: Authorization requests are logged by fingerprint
The system SHALL name an authorization request on its log lines by a fingerprint, `authorizationRequestRef`: the first 12 characters of the
unpadded base64url SHA-256 of the request id. It SHALL NOT log the request id itself.

#### Scenario: A request is followed in the logs by fingerprint
- **WHEN** an authorization request is started and then approved or denied, and its code exchanged
- **THEN** each of those log lines carries the same `authorizationRequestRef`, and none contains the request id

### Requirement: A subject can be erased
The system SHALL delete on request everything it holds about a subject: its sessions, its connected clients, its authorization codes and the
authorization requests they were approved for. For ten minutes after, it SHALL refuse to start anything for that subject, keeping the subject's
id for that long and no other purpose. Erasing SHALL be safe to repeat, and a subject never heard of SHALL be a success.

#### Scenario: A subject is erased
- **WHEN** a caller asks for a subject to be erased
- **THEN** none of its refresh tokens or codes works, its clients are no longer listed, and nothing but its id for ten minutes is left

#### Scenario: A sign-in under way as the subject is erased
- **WHEN** a session is asked for within ten minutes of its subject being erased
- **THEN** it is refused as a conflict and nothing is stored

#### Scenario: Another subject is untouched
- **WHEN** one subject is erased
- **THEN** every other subject's sessions and clients work as before
