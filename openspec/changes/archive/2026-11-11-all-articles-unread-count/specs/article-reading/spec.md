# Spec Delta

## ADDED Requirements

### Requirement: "All articles" unread counter
The system SHALL show in the sidebar, next to "All articles", the number of unread articles of this list, including kept articles whose subscription was deleted. This number MUST NOT depend on the "Unread" filter. No number is shown when there is no unread article.

#### Scenario: Unread articles
- **WHEN** the "All articles" list contains 7 unread articles
- **THEN** "All articles" shows 7 in the sidebar

#### Scenario: Reading an article
- **WHEN** the user themselves selects an unread article
- **THEN** the "All articles" number decreases by 1, like that of its subscription

#### Scenario: Kept article without a subscription
- **GIVEN** a kept unread article whose subscription was deleted
- **WHEN** the user looks at the sidebar
- **THEN** that article is counted in the "All articles" number

#### Scenario: "Unread" filter
- **WHEN** the user turns the "Unread" filter on or off
- **THEN** the "All articles" number does not change

#### Scenario: Everything read
- **WHEN** no article is unread
- **THEN** "All articles" shows no number
