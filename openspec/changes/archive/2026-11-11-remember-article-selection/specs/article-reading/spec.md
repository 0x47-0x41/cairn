# Spec Delta

## ADDED Requirements

### Requirement: Default article selection
When a sidebar entry ("All articles", "Cairn", a tag or a subscription) is displayed without a remembered article visible in its list, the system SHALL select and display the first article of the list. If the list is empty, no article is selected.

#### Scenario: First launch
- **WHEN** the user launches the app for the first time and "All articles" contains articles
- **THEN** the first article of the list is selected and displayed in the reading pane

#### Scenario: Entry never opened
- **WHEN** the user selects a subscription none of whose articles has been selected yet
- **THEN** the first article of this subscription is selected and displayed

#### Scenario: Empty list
- **WHEN** the user selects an entry whose list contains no article
- **THEN** no article is selected and the reading pane indicates that no article is selected

### Requirement: Selection remembered per entry
The system SHALL remember, for each sidebar entry, the last selected article, and select it again when the user comes back to that entry. Each subscription and each tag has its own memory.

#### Scenario: Back to "All articles"
- **GIVEN** the user has selected the third article of "All articles"
- **WHEN** they open "Cairn" or a subscription, then come back to "All articles"
- **THEN** the third article is selected and displayed again

#### Scenario: Independent memories
- **GIVEN** the user has selected article A in subscription X and article B in subscription Y
- **WHEN** they come back to subscription X
- **THEN** article A is selected

#### Scenario: Remembered article absent from the list
- **GIVEN** an entry's remembered article is no longer in its list ("Unread only" filter, search, purge, deletion or unsubscription)
- **WHEN** the user comes back to this entry
- **THEN** the first article of the list is selected

### Requirement: Selection kept between launches
The system SHALL keep from one launch to the next the displayed sidebar entry and the remembered article of each entry. This memory is specific to the device.

#### Scenario: Relaunch
- **GIVEN** the user was reading article A of subscription X
- **WHEN** they quit then relaunch the app
- **THEN** subscription X is displayed with article A selected

#### Scenario: Entry gone
- **GIVEN** the entry displayed when quitting no longer exists at relaunch (subscription deleted, tag gone)
- **WHEN** the user relaunches the app
- **THEN** "All articles" is displayed

## MODIFIED Requirements

### Requirement: Read / unread state
The system SHALL mark an article as read when the user selects it themselves (click or keyboard), and MUST allow putting it back to unread manually or marking all articles of the current list as read. An automatically selected article (default or remembered selection) MUST be displayed without its read state changing.

#### Scenario: Reading an article
- **WHEN** the user themselves selects an unread article
- **THEN** the article is marked read and the unread counter of its subscription decreases

#### Scenario: Automatic selection
- **WHEN** an unread article is automatically selected when opening an entry or at launch
- **THEN** it is displayed and stays unread

#### Scenario: "Unread only" filter and automatic selection
- **WHEN** the "Unread only" filter is active and the first article is automatically selected
- **THEN** it stays unread and visible in the list, and no other article is marked read

#### Scenario: Mark all as read
- **WHEN** the user chooses "Mark all as read" on the current list
- **THEN** all articles of this list become read
