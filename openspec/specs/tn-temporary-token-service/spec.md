# tn-temporary-token-service Specification

## Purpose
Generates and verifies a short-lived, one-time token against an arbitrary owner
string, so any service can build an OTP-style verification flow without
implementing token generation and expiry itself.

## Requirements

### Requirement: Generate a token for an owner
The system SHALL generate a token value for a given owner string, with a
caller-specified type (numeric or base64) and time-to-live in minutes.

#### Scenario: Generate a numeric token
- **WHEN** a caller requests a numeric token for an owner with a given
  time-to-live
- **THEN** the system returns a six-digit numeric token value and its expiry time

#### Scenario: Generate a base64 token
- **WHEN** a caller requests a base64 token for an owner with a given
  time-to-live
- **THEN** the system returns an opaque base64-encoded token value and its expiry
  time

### Requirement: Verify a token
The system SHALL verify a token value against an owner, succeeding only when the
value matches the most recently generated token for that owner and it has not
expired.

#### Scenario: Correct token within its validity period
- **WHEN** a caller verifies the correct token value for an owner before its
  time-to-live has elapsed
- **THEN** the system reports the token as valid

#### Scenario: Incorrect token
- **WHEN** a caller verifies a token value for an owner that does not match the
  most recently generated one
- **THEN** the system reports the token as invalid

#### Scenario: Expired token
- **WHEN** a caller verifies a token value for an owner after its time-to-live has
  elapsed
- **THEN** the system reports the token as invalid

### Requirement: Owner is an opaque string
The system SHALL treat the owner as an opaque string with no interpretation of its
contents — it SHALL NOT require the owner to be an email address, phone number, or
any other specific shape.

#### Scenario: Non-identifier owner accepted
- **WHEN** a caller generates or verifies a token using an owner string that is not
  an email address or phone number
- **THEN** the system processes the request the same way as for any other owner
  string

### Requirement: Structured, masked logging
The system SHALL log generate and verify events as structured (JSON) log entries,
per `tn-claude/standards/logging/README.md`, and SHALL NOT log a token value or the
full owner value unmasked. The current implementation logs the owner in the clear
(`log.info("Generated token for: {}; ...", owner)`) — that does not meet this
requirement when the owner is an email address or phone number, and needs
correcting, not just leaving as-is.

#### Scenario: Generate/verify is logged without leaking the token or owner
- **WHEN** the system generates or verifies a token
- **THEN** it emits a structured log entry describing the event, and that entry
  does not contain the unmasked token value or the unmasked owner value

### Requirement: Token generation is limited per owner
The system SHALL limit how many tokens may be generated for one owner within a
configured time window, across every instance of the service. A generate request
over the limit SHALL be rejected without generating a token and without changing
or removing the owner's existing token.

#### Scenario: Generation within the limit
- **WHEN** a caller generates tokens for an owner no more often than the limit
  allows within the window
- **THEN** each request returns a new token, as before

#### Scenario: Generation over the limit is rejected
- **WHEN** a caller generates more tokens for an owner than the limit allows within
  the window
- **THEN** the system rejects the additional request with a "too many requests"
  response, generates no token, and the owner's most recent token remains
  verifiable

#### Scenario: The limit applies per owner
- **WHEN** one owner has reached the limit and a caller generates a token for a
  different owner
- **THEN** the system generates the token for the other owner

#### Scenario: Generation is allowed again once the window has passed
- **WHEN** an owner reached the limit and the window has since elapsed for their
  earlier requests
- **THEN** the system generates a new token for that owner

#### Scenario: Concurrent requests do not exceed the limit
- **WHEN** more generate requests for the same owner than the limit allows arrive
  at the same time, at any instances of the service
- **THEN** the system generates at most as many tokens as the limit allows and
  rejects the rest

### Requirement: Failed verification attempts are limited per token
The system SHALL count failed verification attempts against an owner's most
recently generated token, and once the count reaches a configured limit SHALL
invalidate that token, so that no value — including the correct one — verifies
until a new token is generated. Failed attempts SHALL NOT be reported differently
from any other invalid verification.

#### Scenario: A correct value within the limit verifies
- **WHEN** a caller submits fewer incorrect values than the limit and then the
  correct value, before the token expires
- **THEN** the system reports the correct value as valid

#### Scenario: Reaching the limit invalidates the token
- **WHEN** a caller submits as many incorrect values for an owner's token as the
  limit allows, then submits the correct value
- **THEN** the system reports the correct value as invalid

#### Scenario: A new token starts a fresh count
- **WHEN** an owner's token was invalidated by reaching the limit and a new token is
  then generated for that owner
- **THEN** the new token's correct value verifies as valid

#### Scenario: Concurrent failed attempts are all counted
- **WHEN** several incorrect values for the same owner's token are submitted at the
  same time, at any instances of the service
- **THEN** every one of them counts towards the limit

### Requirement: An owner is kept no longer than needed
The system SHALL delete expired tokens, and generate requests the generation limit no longer counts, without waiting for the owner to ask
again: an owner is often someone's email address, and one who asks once may never return. It SHALL do so under the owner's lock, so that
no generate or verify fails because the token it has read was deleted.

#### Scenario: Nothing is kept of an owner who never returns
- **WHEN** an owner's token has expired, the generation window has passed, and no one asks for that owner again
- **THEN** the system keeps nothing that holds the owner

#### Scenario: An expired token's owner is still limited
- **WHEN** an owner has reached the generation limit and their token expires and is deleted within the window
- **THEN** a further generate request is still rejected
