## ADDED Requirements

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
