# Spec Delta

## MODIFIED Requirements

### Requirement: Purge unkept articles
The system SHALL automatically delete, at launch, the unkept articles whose publication date exceeds the configured retention period ("Retain unkept articles": 7, 14 or 30 days, 2, 3 or 6 months, 1 year; 30 days by default). Kept articles and unread articles of the "Read later" queue MUST NOT be purged.

#### Scenario: Old unkept article
- **GIVEN** the retention period is 30 days
- **WHEN** the application starts and an unkept article is more than 30 days old
- **THEN** that article is deleted

#### Scenario: Old kept article
- **WHEN** the application starts and a kept article exceeds the retention period
- **THEN** that article is retained

#### Scenario: Extended period
- **GIVEN** the retention period is 3 months
- **WHEN** the application starts and an unkept article is 45 days old
- **THEN** that article is retained

#### Scenario: Old article in the queue
- **GIVEN** the retention period is 30 days
- **WHEN** the application starts and an unread article of the "Read later" queue is more than 30 days old
- **THEN** that article is retained

### Requirement: Article menu
The system SHALL offer in the menu bar an "Article" menu with the same actions, in the same order, as an article's context menu. They MUST apply to the displayed article or to the selected articles, and be disabled when no article list is displayed. Keep MUST have the shortcut ⇧⌘L, Read later ⇧⌘D, Mark as read or unread ⇧⌘U, and Open in browser ⌘↩.

#### Scenario: Toggle from the keyboard
- **GIVEN** a read article is displayed
- **WHEN** the user presses ⇧⌘U, then ⇧⌘U again
- **THEN** the article becomes unread, then read again

#### Scenario: Multi-selection
- **GIVEN** three unread articles are selected
- **WHEN** the user chooses Article > Mark as read
- **THEN** the three articles are read

#### Scenario: No article list
- **WHEN** "Daily digests" is displayed
- **THEN** the actions of the "Article" menu are disabled

#### Scenario: Read later from the keyboard
- **GIVEN** an unread article is displayed
- **WHEN** the user presses ⇧⌘D
- **THEN** the article is added to the "Read later" queue
