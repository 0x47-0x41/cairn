## ADDED Requirements

### Requirement: "Today" view
The system SHALL offer in the sidebar, under "All articles", a "Today" entry that displays the articles of all subscriptions published since midnight (local time), with next to it the number of those articles that are unread, with no number when there are none. This view MUST behave like "All articles" for search, the "Unread" filter, order and next unread.

#### Scenario: Articles of the day
- **GIVEN** an article published this morning and another last night
- **WHEN** the user selects "Today"
- **THEN** only this morning's article is displayed

#### Scenario: Counter
- **GIVEN** three articles published today, two of them unread
- **WHEN** the user looks at the sidebar
- **THEN** "Today" shows 2
