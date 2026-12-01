# Spec Delta

## MODIFIED Requirements

### Requirement: Folder view
The system SHALL display, when the user selects a folder in the sidebar, the articles of all subscriptions in that folder, from newest to oldest. This view MUST offer, like a subscription's, search, the "Unread" filter and its own remembered selection.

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

### Requirement: Default article selection
When a sidebar entry ("All articles", "Cairn", a tag, a folder or a subscription) is displayed without a remembered article visible in its list, the system SHALL display no article: no row is selected and the reading pane indicates that no article is selected, with its buttons grayed out.

#### Scenario: First launch
- **WHEN** the user launches the app for the first time and "All articles" contains articles
- **THEN** no article is selected and the reading pane indicates "No article selected"

#### Scenario: Entry never opened
- **WHEN** the user selects a subscription none of whose articles has been selected yet
- **THEN** its articles are listed without any being selected or displayed

#### Scenario: Empty list
- **WHEN** the user selects an entry whose list contains no article
- **THEN** no article is selected and the reading pane indicates that no article is selected

### Requirement: Selection remembered per entry
The system SHALL remember, for each sidebar entry, the last selected article, and select it again when the user returns to that entry. Each subscription and each tag has its own memory.

#### Scenario: Return to "All articles"
- **GIVEN** the user has selected the third article of "All articles"
- **WHEN** they open "Cairn" or a subscription, then return to "All articles"
- **THEN** the third article is selected and displayed again

#### Scenario: Independent memories
- **GIVEN** the user has selected article A in subscription X and article B in subscription Y
- **WHEN** they return to subscription X
- **THEN** article A is selected

#### Scenario: Remembered article missing from the list
- **GIVEN** an entry's remembered article is no longer in its list ("Unread" filter, search, purge, deletion or unsubscription)
- **WHEN** the user returns to that entry
- **THEN** no article is selected and the reading pane indicates "No article selected"

### Requirement: Read / unread state
The system SHALL mark an article as read when the user selects it themselves (click or keyboard) and it is the only selected article, and MUST allow putting it back to unread manually or marking all the articles of the current list as read. An automatically selected article (remembered selection) or one that is part of a selection of several articles MUST be displayed or selected without its read state changing.

#### Scenario: Reading an article
- **WHEN** the user themselves selects an unread article
- **THEN** the article is marked read and its subscription's unread counter decreases

#### Scenario: Automatic selection
- **WHEN** a remembered unread article is selected again when an entry is opened or at launch
- **THEN** it is displayed and stays unread

#### Scenario: "Unread" filter and automatic selection
- **WHEN** the "Unread" filter is active and the remembered unread article is selected again when the entry is opened
- **THEN** it stays unread and visible in the list, and no other article is marked read

#### Scenario: Mark all as read
- **WHEN** the user chooses "Mark all as read" on the current list
- **THEN** all the articles of that list become read

#### Scenario: Multiple selection
- **WHEN** the user selects three unread articles with ⌘-click
- **THEN** all three stay unread
