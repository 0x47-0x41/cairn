## ADDED Requirements

### Requirement: Hide duplicates
The system SHALL show only one article per normalized link in the lists that gather several subscriptions: "All articles", "Today", a folder's view and the selection of several subscriptions, including during a search or with the "Unread" filter. The displayed article MUST be, in this order, a kept copy, otherwise an unread copy, otherwise the most recent. A subscription's view and the cairn and tag views MUST continue to show all their articles.

#### Scenario: All articles list
- **GIVEN** the same link arrived through "Blog" and through "Aggregator"
- **WHEN** the user opens "All articles"
- **THEN** a single row shows that article

#### Scenario: A subscription's view
- **GIVEN** the same link arrived through "Blog" and through "Aggregator"
- **WHEN** the user opens "Aggregator"
- **THEN** the "Aggregator" copy is listed

#### Scenario: Kept copy
- **GIVEN** the "Aggregator" copy is kept and the "Blog" one is not
- **WHEN** the user opens "All articles"
- **THEN** the displayed row is the kept copy, with its cairn mark
