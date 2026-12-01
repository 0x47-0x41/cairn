## ADDED Requirements

### Requirement: One copy per link in the digest
The system SHALL summarize and list only one article per normalized link, even when that link arrived through several subscriptions within the 24 hours.

#### Scenario: Article received twice
- **GIVEN** the same link arrived through two subscriptions in the last 24 hours
- **WHEN** the digest is produced
- **THEN** the article appears once in the text sent to the AI and in the list that follows the digest
