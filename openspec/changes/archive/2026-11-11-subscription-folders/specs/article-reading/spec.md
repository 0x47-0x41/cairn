## ADDED Requirements

### Requirement: Folder view
The system SHALL display, when the user selects a folder in the sidebar, the articles of all subscriptions in that folder, from newest to oldest. This view MUST offer, like a subscription's, search, the "Unread" filter, default selection and its own remembered selection.

#### Scenario: Selecting a folder
- **WHEN** the user selects a folder containing two subscriptions
- **THEN** the articles of both subscriptions are listed together from newest to oldest, and no others

#### Scenario: Search in a folder
- **WHEN** the user searches for a word in a folder's view
- **THEN** only the articles of that folder's subscriptions that contain this word are listed

#### Scenario: Folder memory
- **GIVEN** the user has selected an article in a folder's view
- **WHEN** they open another entry then return to that folder
- **THEN** the same article is selected again

#### Scenario: Empty folder
- **WHEN** the user selects a folder without subscriptions
- **THEN** the list is empty and no article is selected

#### Scenario: Deleted folder
- **WHEN** the displayed folder is deleted
- **THEN** the "All articles" view is displayed
