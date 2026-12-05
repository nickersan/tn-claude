# Spec Delta

## RENAMED Requirements
- FROM: `### Requirement: The system does not accept caller-supplied claims beyond roles`
- TO: `### Requirement: The system accepts only roles, an audience and a client id from the caller`

## MODIFIED Requirements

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
- **THEN** every access token of the session has that `aud` and `client_id`, and the refresh token has neither

#### Scenario: Nothing new asked, nothing new issued
- **WHEN** a caller issues a session with no audience and no client id
- **THEN** its access tokens have no `aud` and no `client_id`

### Requirement: A session can be ended by its refresh token
The system SHALL end the session a refresh token belongs to when that token is
presented to revoke it, whether it is the session's current token or its
previous one, so neither can refresh again, including within the grace period.
It SHALL also end every client session that session approved. Other sessions of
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

#### Scenario: Revoking a session ends the clients it approved
- **WHEN** a subject's session that approved a client is revoked
- **THEN** that client's session cannot refresh, and a client approved from another of the subject's sessions still can

#### Scenario: Revoking an ended session succeeds
- **WHEN** a caller revokes a genuine refresh token whose session has already
  been revoked, purged or has expired
- **THEN** the system accepts the request and changes nothing

#### Scenario: Only a refresh token can revoke
- **WHEN** a caller presents an access token, a token that fails signature
  verification, or a malformed token to revoke a session
- **THEN** the system rejects the request and ends no session

## ADDED Requirements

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
