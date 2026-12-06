# Spec Delta

## MODIFIED Requirements

### Requirement: A session can be ended by its refresh token
The system SHALL end the session a refresh token belongs to when that token is
presented to revoke it, whether it is the session's current token or its
previous one, so neither can refresh again, including within the grace period. Other sessions of
the same subject SHALL be unaffected. A genuine refresh token whose session no
longer exists, or which has itself expired, SHALL be accepted and change nothing.
Anything that is not a genuine refresh token SHALL be rejected and end no session.
A caller MAY name a client id when revoking; the token SHALL then be one issued to a session of that client, and any other token,
including one of a session with no client, SHALL be rejected and end no session.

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

#### Scenario: A client revokes its own session
- **WHEN** a caller revokes a client session's refresh token naming that session's client
- **THEN** the session ends and cannot refresh

#### Scenario: Another client cannot revoke a client's session
- **WHEN** a caller revokes a refresh token naming a client other than the session's, or naming a client for a session with no client
- **THEN** the system rejects the request and the session still refreshes

## ADDED Requirements

### Requirement: Authorization requests are logged by fingerprint
The system SHALL name an authorization request on its log lines by a fingerprint, `authorizationRequestRef`: the first 12 characters of the
unpadded base64url SHA-256 of the request id. It SHALL NOT log the request id itself.

#### Scenario: A request is followed in the logs by fingerprint
- **WHEN** an authorization request is started and then approved or denied, and its code exchanged
- **THEN** each of those log lines carries the same `authorizationRequestRef`, and none contains the request id
