## ADDED Requirements

### Requirement: Mark read by swiping
The system SHALL offer, when swiping right on a row of the article list, "Mark as read" for an unread article and "Mark as unread" for a read article. The action MUST apply to the row's article alone and MUST NOT change the selection.

#### Scenario: Mark read
- **GIVEN** an unread article is not selected
- **WHEN** the user swipes its row to the right and chooses "Mark as read"
- **THEN** the article is read, its subscription's unread counter decreases and the selection is unchanged

#### Scenario: Mark unread
- **WHEN** the user swipes to the right the row of a read article and chooses "Mark as unread"
- **THEN** the article becomes unread again

### Requirement: Set aside by swiping
The system SHALL offer, when swiping left on a row of the article list, "Read later" ("Remove from Read later" for an article in the queue) and "Remove from cairn" for a kept article. "Keep in cairn" MUST be offered for an unkept article only if there is only one cairn. Removing an article that has notes or tags MUST ask for confirmation, as elsewhere. The action MUST NOT change the selection or mark the article read.

#### Scenario: Read later
- **WHEN** the user swipes to the left the row of an article outside the queue and chooses "Read later"
- **THEN** the article enters the "Read later" queue, unread

#### Scenario: Keep with a single cairn
- **GIVEN** there is only one cairn and the article is not kept
- **WHEN** the user swipes its row to the left and chooses "Keep in cairn"
- **THEN** the article is kept in that cairn

#### Scenario: Several cairns
- **GIVEN** the cairns "Personal" and "Work" exist and the article is not kept
- **WHEN** the user swipes its row to the left
- **THEN** only the "Read later" action is offered

#### Scenario: Remove an annotated article
- **GIVEN** a kept article has a note
- **WHEN** the user swipes its row to the left and chooses "Remove from cairn"
- **THEN** a confirmation announces that its notes and tags will be lost, and the article is removed only after confirmation

