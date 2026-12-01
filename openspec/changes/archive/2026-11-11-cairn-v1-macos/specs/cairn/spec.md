# Spec Delta

## Purpose

The cairn durably keeps the articles the user deems worth remembering, with their own notes and tags, and lets them be found again through search.

## ADDED Requirements

### Requirement: Keep an article
The system SHALL allow keeping an article and no longer keeping it. A kept article MUST remain available even if its subscription is deleted or if it disappears from the feed.

#### Scenario: Keeping an article
- **WHEN** the user keeps an article
- **THEN** the article appears in the Cairn view

#### Scenario: No longer keeping
- **WHEN** the user removes an article from the cairn
- **THEN** the article disappears from the Cairn view and is subject to the purge again

### Requirement: Delete an orphan article
The system SHALL allow manually deleting, after confirmation, an article whose subscription has been deleted, whether it is kept or not. An article from a followed subscription MUST NOT be manually deletable, since the next refresh would recreate it.

#### Scenario: Deleting an orphan article
- **WHEN** the user deletes an article whose subscription has been deleted and confirms
- **THEN** the article disappears permanently, along with its note and tags

#### Scenario: Article from a followed subscription
- **WHEN** the user opens the context menu of an article from a followed subscription
- **THEN** no delete action is offered

### Requirement: Cairn view
The system SHALL offer a Cairn view listing all kept articles, from most recently kept to oldest.

#### Scenario: Browsing the cairn
- **WHEN** the user opens the Cairn view
- **THEN** the kept articles are listed from most recently kept to oldest

### Requirement: Personal note
The system SHALL allow writing and editing a free-text note on a kept article. The note MUST be saved without any explicit save action.

#### Scenario: Entering a note
- **WHEN** the user writes a note on a kept article then relaunches the application
- **THEN** the note is still there

#### Scenario: Removing an annotated article
- **WHEN** the user removes from the cairn an article that has a note
- **THEN** a confirmation is requested before losing the note

### Requirement: Tags
The system SHALL allow adding and removing tags on a kept article, reusing existing tags. Tags MUST be case-insensitive ("Swift" and "swift" are the same tag).

#### Scenario: Adding an existing tag
- **WHEN** the user types the beginning of an already used tag
- **THEN** the existing tag is suggested

#### Scenario: Filter by tag
- **WHEN** the user selects a tag in the Cairn view
- **THEN** only the kept articles carrying that tag are displayed

### Requirement: Search in the cairn
The system SHALL allow searching among kept articles for text present in the title, content, note or tags, regardless of case and accents.

#### Scenario: Search in a note
- **WHEN** the user searches for a word that only appears in the note of a kept article
- **THEN** that article is in the results

#### Scenario: Search without accents
- **WHEN** the user searches for "deploiement" and a kept article contains "Déploiement"
- **THEN** that article is in the results
