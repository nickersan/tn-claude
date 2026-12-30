# Delta: tn-notification-service

## ADDED Requirements

### Requirement: The email channel is chosen, never assumed
The system SHALL NOT start unless its email channel is named: a real provider, or the logging stand-in for places where no message is
real. It SHALL refuse phone numbers unless a channel is named for them.

#### Scenario: No email channel is named
- **WHEN** the service starts with no email channel configured
- **THEN** it fails to start, naming the missing setting

#### Scenario: The provider's settings are incomplete
- **WHEN** the service starts with the provider chosen and no sender
- **THEN** it fails to start

#### Scenario: A phone number with no channel for it
- **WHEN** a caller sends to a phone number and no phone channel is named
- **THEN** the request is refused and nothing is logged of the message

### Requirement: An email says who it is from and what it is about
The system SHALL send an email from the deployment's sender and reply-to, with the caller's subject, or the deployment's default when none
is given, and SHALL end it with the deployment's footer if there is one.

#### Scenario: An email with a subject
- **WHEN** a caller sends an email with a subject
- **THEN** the provider is given that subject, the sender, the reply-to and the message with its footer

#### Scenario: An email with no subject
- **WHEN** a caller sends an email with no subject
- **THEN** it has the default subject

### Requirement: A slow provider does not hold the caller
The system SHALL give up on the provider within a set time and report the failure.

#### Scenario: The provider does not answer
- **WHEN** the provider takes longer than the time allowed
- **THEN** the failure is reported to the caller

## MODIFIED Requirements

### Requirement: Dispatch failure is reported, not swallowed
The system SHALL report a delivery failure to the caller rather than silently discarding it, telling a message the provider refuses, which
will not succeed if repeated, from a provider that cannot be used just now. It SHALL log every failure once, as an error.

#### Scenario: Underlying provider is unavailable
- **WHEN** the provider for the identifier's channel is unavailable or returns an
  error
- **THEN** the system reports the failure to the caller instead of indicating
  success

#### Scenario: The provider refuses the message
- **WHEN** the provider will not send this message, as to an address it does not allow
- **THEN** the caller is told it was refused, not that the service is unavailable

#### Scenario: A failure is logged without the address
- **WHEN** the provider's error names the recipient
- **THEN** one error line is logged with a reason, holding neither the address nor the message
