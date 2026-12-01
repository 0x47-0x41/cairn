## ADDED Requirements

### Requirement: Go to the next unread
The system SHALL open, when the article list has focus and the user presses Space or N, the next unread article of the displayed list after the current article, wrapping to the top after the last one. The opened article MUST be marked as read and made visible in the list. With no unread article, the system MUST play the alert sound and change nothing.

#### Scenario: Unread article further down
- **GIVEN** the current article is the second in the list and the fifth is the first unread after it
- **WHEN** the user presses Space
- **THEN** the fifth article is displayed, marked as read, and the list scrolls to it

#### Scenario: Wrap to the top
- **GIVEN** no unread article after the current article, but an unread one higher up
- **WHEN** the user presses N
- **THEN** that higher unread article is displayed

#### Scenario: Everything is read
- **WHEN** the user presses Space and no article in the list is unread
- **THEN** the alert sound plays and the current article stays displayed

#### Scenario: Space in the article
- **WHEN** focus is in the displayed article and the user presses Space
- **THEN** the article scrolls, without changing article
