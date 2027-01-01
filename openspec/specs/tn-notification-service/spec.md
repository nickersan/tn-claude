# tn-notification-service Specification

## Purpose
Dispatches a message to an email address or a phone number, behind one
interface, so consuming services never integrate with an SMS/email provider
directly.

## Requirements

### Requirement: Dispatch a message to an identifier
The system SHALL accept a message and an identifier (email address or phone
number) and SHALL deliver that message through the channel matching the
identifier's type.

#### Scenario: Dispatch to an email address
- **WHEN** a caller submits a message and an email-address identifier
- **THEN** the system delivers the message by email to that address

#### Scenario: Dispatch to a phone number
- **WHEN** a caller submits a message and a phone-number identifier
- **THEN** the system delivers the message by SMS to that number

### Requirement: Channel choice is not the caller's concern
The system SHALL determine the delivery channel (email or SMS) from the
identifier's type; it SHALL NOT require the caller to name a provider or
channel-specific API.

#### Scenario: Caller does not specify a channel
- **WHEN** a caller submits a message and an identifier without naming a delivery
  channel or provider
- **THEN** the system still delivers the message via the channel matching the
  identifier's type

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

### Requirement: Structured, masked logging — message content never appears
The system SHALL log dispatch attempts as structured (JSON) log entries, per
`tn-claude/standards/logging/README.md`, and SHALL NOT log the message content or
the full identifier value unmasked. This is the highest-value place in the layer to
get masking right: the message content dispatched through this service is routinely
a one-time passcode, and a passcode leaked into a log is a direct account-takeover
path.

#### Scenario: A dispatch is logged without leaking the message
- **WHEN** the system dispatches a message to an identifier
- **THEN** it emits a structured log entry describing the attempt and its outcome,
  and that entry does not contain the message content or the unmasked identifier
  value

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
The system SHALL send an email from the deployment's default sender, or the one the caller names, with that sender's reply-to, and with the
caller's subject, or the deployment's default when none is given, and SHALL end it with that sender's footer if there is one.

#### Scenario: An email with a subject
- **WHEN** a caller sends an email with a subject
- **THEN** the provider is given that subject, the sender, the reply-to and the message with its footer

#### Scenario: An email with no subject
- **WHEN** a caller sends an email with no subject
- **THEN** it has the default subject

#### Scenario: An email from a named sender
- **WHEN** a caller sends an email and names one of the deployment's senders
- **THEN** the provider is given that sender, its reply-to and its footer, and nothing of the default sender's

### Requirement: A caller sends only as a sender the deployment names
The system SHALL take a sender by its name in the deployment's configuration, never as an address, and SHALL refuse a name the deployment
does not have as the caller's error, sending nothing and logging neither the name nor anything else of the request. A caller that names none
SHALL be given the default sender. A text message has no sender, and one that is given SHALL be ignored.

#### Scenario: A sender the deployment does not have
- **WHEN** a caller names a sender that is not configured, or gives an address
- **THEN** the request is refused as invalid, nothing is sent, and one error line is logged with a reason and not the name

#### Scenario: A named sender with no address
- **WHEN** the service starts with the provider chosen and a named sender that has no address to send from
- **THEN** it fails to start, naming the missing setting

### Requirement: The logging channel shows the email that would be sent
The email channel that logs instead of sending SHALL log the recipient and the text in the clear, as the email would have it, footer included,
with who it is from, its reply-to and its subject as fields of their own, so that scripts and acceptance suites can read them.

#### Scenario: An email is logged in place of being sent
- **WHEN** an email is sent through the logging channel
- **THEN** one line has the recipient, the text with its sender's footer, and the fields `from`, `replyTo` and `subject`

### Requirement: A slow provider does not hold the caller
The system SHALL give up on the provider within a set time and report the failure.

#### Scenario: The provider does not answer
- **WHEN** the provider takes longer than the time allowed
- **THEN** the failure is reported to the caller

### Requirement: A recipient can be forgotten
The system SHALL take an email address off the provider's list of addresses not to send to, as it is given and in lower case, when a caller
asks for its recipient to be forgotten by email address, phone number or both. An address not on the list SHALL be a success. It SHALL hold
nothing of a recipient itself, and SHALL never log the address in the clear.

#### Scenario: An address that bounced is forgotten
- **WHEN** a caller asks for a recipient to be forgotten whose address is on the provider's list
- **THEN** the address is no longer on it

#### Scenario: The provider can't be used
- **WHEN** the provider does not answer, or gives the service no permission
- **THEN** the caller is told of a failure worth trying again

#### Scenario: Nobody is named
- **WHEN** a request has neither an email address nor a phone number, or one that is not valid
- **THEN** it is refused as the caller's error
