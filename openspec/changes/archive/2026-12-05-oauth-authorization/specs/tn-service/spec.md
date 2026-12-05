# Spec Delta

## RENAMED Requirements
- FROM: `### Requirement: Verify a tn-auth-service access token`
- TO: `### Requirement: Verify an access token`

## MODIFIED Requirements

### Requirement: Verify an access token
The system SHALL verify an access token's signature against the configured issuer's keys, and SHALL check its expiry and issuer and, when a
service configures accepted audiences, that its `aud` holds one of them. A token with a `token_use` claim SHALL be accepted only if that
claim is the string `access`. A token without one is judged by the other checks alone, as a standard access token from another
authorization server is. A token that passes SHALL yield its member, from the configured claim (the subject by default), which MAY be
absent. A token that fails any check SHALL be rejected as unauthenticated (401). A caller that requires the member SHALL have a token
without one rejected as unauthenticated.

#### Scenario: A valid access token yields its subject
- **WHEN** a service verifies an unexpired access token signed by the issuer's key with the configured issuer
- **THEN** verification returns the token's subject

#### Scenario: A valid access token without a subject
- **WHEN** a service verifies a valid access token with no subject, or a blank one
- **THEN** verification returns no subject
- **AND** a service that requires the subject has the token rejected as unauthenticated

#### Scenario: A refresh token is not accepted
- **WHEN** a service verifies a token whose `token_use` is `refresh` or not a string
- **THEN** verification fails as unauthenticated

#### Scenario: A token without token_use is a standard access token
- **WHEN** a service verifies a token from its configured issuer, signed with a published key, with no `token_use`
- **THEN** verification passes if every other check does

#### Scenario: A token for another audience is not accepted
- **WHEN** a service with accepted audiences verifies a token whose `aud` holds none of them, or that has no `aud`
- **THEN** verification fails as unauthenticated

#### Scenario: No audiences configured, none checked
- **WHEN** a service configures no accepted audiences and verifies a token with no `aud`
- **THEN** verification passes if every other check does

#### Scenario: An expired, foreign or malformed token is not accepted
- **WHEN** a service verifies a token that has expired, is signed by another key, has another issuer, or isn't a JWT at all
- **THEN** verification fails as unauthenticated

### Requirement: Read the roles in a tn-auth-service access token
The system SHALL let a service read the roles of an access token that passes verification, from the configured claim (`roles` by default),
in order, and ask whether it holds a given role (matched exactly). A token with no such claim SHALL have none. A token whose roles claim is
not a list of strings SHALL be rejected as unauthenticated (401), as SHALL a token that fails verification, including a refresh token. A
role in a token is what the holder was when the session was made, so it does not change for the life of the session.

#### Scenario: A token's roles are read in order
- **WHEN** a service reads the roles of a valid access token whose `roles` claim is `["system-administrator", "support"]`
- **THEN** it gets both, in that order, and the token holds each of them but not `moderator`, `system` or `System-Administrator`

#### Scenario: A token without roles
- **WHEN** a service reads the roles of a valid access token with no `roles` claim or an empty one
- **THEN** it gets none, and the token holds no role

#### Scenario: A refresh token's roles are not read
- **WHEN** a service reads the roles of a refresh token, or of an expired, foreign or malformed token
- **THEN** verification fails as unauthenticated

#### Scenario: Roles that are not a list of strings
- **WHEN** a service reads the roles of a valid access token whose `roles` is a string, or a list of numbers
- **THEN** verification fails as unauthenticated

#### Scenario: Roles from another claim
- **WHEN** a service configured to read roles from `https://example.test/roles` reads a token with that claim
- **THEN** it gets the roles from it

### Requirement: A service creates its own verifier
The system SHALL let a service create a verifier either from a public key, given as a key or as base64 X.509 text (whitespace ignored),
and the expected issuer, or from properties naming the issuer, a JWKS URI or none (the keys then found from the issuer's published
metadata), the accepted audiences and the claim names. A verifier using a key set SHALL fetch it again when a token names a key it does
not hold. The system SHALL NOT create a verifier or read any property unless a service asks it to.

#### Scenario: A verifier from a pasted key
- **WHEN** a service creates a verifier from the base64 public key text, line breaks included, and the issuer
- **THEN** that verifier accepts access tokens signed with the matching private key

#### Scenario: A verifier from the issuer's metadata
- **WHEN** a service creates a verifier from properties naming only an issuer whose metadata gives a `jwks_uri`
- **THEN** that verifier accepts access tokens signed with a key in that set

#### Scenario: A rotated key is picked up
- **WHEN** the issuer starts signing with a new key and publishes it
- **THEN** a verifier using the key set accepts tokens signed with it without being recreated

#### Scenario: A service that doesn't use the verifier is unaffected
- **WHEN** a service depending on `tn-service` doesn't create a verifier
- **THEN** it starts and behaves as before

## ADDED Requirements

### Requirement: Read the scopes and client of an access token
The system SHALL let a service read the scopes of an access token that passes verification, from a `scope` string (space-separated) or a
`scp` list, and its client id from `client_id`, else `azp`, else `cid`, and its audiences. A token without them SHALL have none. A
malformed `scope`, `scp` or `aud` SHALL be rejected as unauthenticated (401).

#### Scenario: Scopes from a string
- **WHEN** a service reads a valid access token whose `scope` is `spots:read posts:write`
- **THEN** it gets both scopes

#### Scenario: Scopes from a list
- **WHEN** a service reads a valid access token whose `scp` is `["spots:read"]`
- **THEN** it gets that scope

#### Scenario: The client from azp
- **WHEN** a service reads a valid access token with no `client_id` and an `azp` of `abc`
- **THEN** its client id is `abc`

#### Scenario: A token from a project's own sign-in
- **WHEN** a service reads a valid access token with no scope and no client
- **THEN** it gets no scopes and no client id
