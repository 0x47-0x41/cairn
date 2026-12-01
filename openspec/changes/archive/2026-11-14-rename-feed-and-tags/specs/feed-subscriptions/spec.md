## ADDED Requirements

### Requirement: Rename a subscription
The system SHALL offer "Rename…" in a subscription's context menu. The new title MUST replace the feed's in the sidebar, the article list and the articles already received, and MUST be kept on subsequent refreshes. An empty title MUST be refused.

#### Scenario: Shorter title
- **WHEN** the user renames "Simon Willison's Weblog" to "Simon"
- **THEN** the sidebar and the rows of its articles show "Simon"

#### Scenario: Refresh
- **GIVEN** a renamed subscription
- **WHEN** its feeds are refreshed
- **THEN** it keeps the title chosen by the user

#### Scenario: Empty title
- **WHEN** the user confirms an empty title
- **THEN** an error is shown and the title does not change
