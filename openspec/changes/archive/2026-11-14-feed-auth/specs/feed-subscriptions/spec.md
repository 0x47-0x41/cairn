## ADDED Requirements

### Requirement: Password-protected feed
The system SHALL, when the server of an added address asks for authentication (HTTP 401), ask for a username and password then retry, and MUST offer "Credentials…" in a subscription's menu to change or remove them. Credentials MUST be stored in the macOS keychain, per site, sent as HTTP Basic with each request to that site, and MUST NOT appear in the backup.

#### Scenario: Add a protected feed
- **WHEN** the user adds a feed whose server answers 401
- **THEN** Cairn asks for a username and password, then subscribes if the server accepts them

#### Scenario: Credentials removed
- **GIVEN** a subscription with credentials
- **WHEN** the user empties the username in "Credentials…"
- **THEN** the credentials are removed from the keychain and the next refresh fails with "This site requires a username and password."
