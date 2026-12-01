# read-later Specification

## Purpose
The "Read later" queue sets aside articles to read soon, without keeping them in a cairn: they leave it on their own once read.

## Requirements

### Requirement: Put an article in the queue
The system SHALL allow adding an article to the "Read later" queue and removing it from it, independently of "keep": the article is filed in no cairn and receives no note or tag. An already read article added to the queue MUST become unread again.

#### Scenario: Add an unread article
- **WHEN** the user chooses "Read later" on an unread article
- **THEN** the article appears in the "Read later" view and appears in no cairn

#### Scenario: Add an already read article
- **WHEN** the user chooses "Read later" on a read article
- **THEN** the article becomes unread again and appears in the "Read later" view

#### Scenario: Remove from the queue
- **WHEN** the user chooses "Remove from Read later" on an article in the queue
- **THEN** the article disappears from the "Read later" view and its read state does not change

#### Scenario: Kept article
- **GIVEN** an article is kept in the "Pro" cairn
- **WHEN** the user adds it to the queue
- **THEN** it is both in "Pro" and in "Read later", with its note and tags

### Requirement: Leaving the queue when read
An article in the queue SHALL leave it as soon as it is read, and come back to it if it is set back to unread, however it becomes so (selection, "Mark as read", "Mark all as read"). The displayed article MUST stay in the list of the "Read later" view as long as it is selected.

#### Scenario: Read an article from the queue
- **WHEN** the user selects an article in the "Read later" view
- **THEN** the article is displayed, stays in the list, and is no longer there once the user selects another article or leaves the view

#### Scenario: Marked as read elsewhere
- **WHEN** the user reads, from its subscription, an article that is in the queue
- **THEN** the article is no longer in the "Read later" view

#### Scenario: Set back to unread
- **GIVEN** an article left the queue by being read
- **WHEN** the user marks it as unread
- **THEN** it comes back to the queue, in its original place

### Requirement: Read later view
The system SHALL offer in the sidebar a "Read later" entry, below "Today", showing the number of articles in the queue and listing them from most recently added to oldest.

#### Scenario: Viewing the queue
- **GIVEN** the user added A then B to the queue
- **WHEN** they open "Read later"
- **THEN** B is listed before A, and the entry shows 2

#### Scenario: Empty queue
- **WHEN** the queue is empty
- **THEN** the "Read later" entry stays displayed, without a number

### Requirement: Read later on several articles
The action SHALL apply to the whole selection: "Read later" adds to the queue the articles that are not in it; when all selected articles are in the queue, the action becomes "Remove from Read later" and removes them all from it.

#### Scenario: Mixed selection
- **GIVEN** three articles are selected, one of which is already in the queue
- **WHEN** the user chooses "Read later"
- **THEN** all three are in the queue

#### Scenario: All in the queue
- **GIVEN** two articles from the queue are selected
- **WHEN** the user chooses "Remove from Read later"
- **THEN** neither is in the queue any more
