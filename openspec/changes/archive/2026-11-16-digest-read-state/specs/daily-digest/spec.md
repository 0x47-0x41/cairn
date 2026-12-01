# Spec Delta

## ADDED Requirements

### Requirement: Read and unread digests
The system SHALL keep a read or unread state for each daily digest. A digest that has just been produced MUST be unread, and it becomes read as soon as it is displayed alone in the reading pane. The digest list MUST flag each unread digest with the same dot as unread articles. Digests produced before this state existed are read.

#### Scenario: New digest
- **WHEN** a digest is produced, automatically or on demand
- **THEN** it appears in the list with the unread dot

#### Scenario: Display a digest
- **GIVEN** an unread digest
- **WHEN** the user displays it in the reading pane, from the list or from its notification
- **THEN** it is read and its dot disappears

#### Scenario: Several digests selected
- **GIVEN** two unread digests
- **WHEN** the user selects them together
- **THEN** they stay unread, since the pane only displays their number

#### Scenario: Digests from before the update
- **GIVEN** digests produced before the version that introduces the read / unread state
- **WHEN** the user opens the digest list after the update
- **THEN** none of them has the unread dot

### Requirement: Change a digest's read state
The system SHALL offer "Mark as read" or "Mark as unread" in the digest list's context menu, for the clicked digest or the whole selection, and by swiping a row to the right, with the same labels and symbols as for articles. A digest put back to unread MUST stay so until it is displayed again.

#### Scenario: Put back to unread
- **GIVEN** the displayed digest is read
- **WHEN** the user chooses "Mark as unread" in the context menu of its row
- **THEN** the unread dot reappears on its row

#### Scenario: Mark several digests as read
- **GIVEN** three digests selected, at least one of them unread
- **WHEN** the user chooses "Mark as read" in the context menu
- **THEN** the three are read

#### Scenario: Swipe a row
- **GIVEN** an unread digest
- **WHEN** the user swipes its row to the right and chooses the offered action
- **THEN** the digest is read

### Requirement: Unread digests filter
The system SHALL offer in the digest list toolbar the same "Unread only" button as the article list, which keeps only unread digests. The displayed digest MUST stay listed until another one is chosen, even once read, and the filter MUST NOT cause another digest to be marked read.

#### Scenario: Turn on the filter
- **GIVEN** two unread digests and three read ones
- **WHEN** the user turns on "Unread only"
- **THEN** the list shows the two unread ones, plus the displayed digest if it is read

#### Scenario: Read under the filter
- **GIVEN** the filter is active
- **WHEN** the user displays an unread digest
- **THEN** it becomes read and stays in the list, and the other unread ones stay unread

### Requirement: Mark all as read
The system SHALL offer in the digest list toolbar the article list's "Mark all as read" button, which marks all listed digests as read.

#### Scenario: Mark all
- **GIVEN** three unread digests
- **WHEN** the user clicks "Mark all as read"
- **THEN** the three are read and the "Daily digests" entry no longer shows a number

### Requirement: Digests selection mode
The system SHALL offer in the digest list toolbar the article list's "Select" button: a click ticks or unticks a digest, the list title gives the number of ticked ones, the reading pane displays that number, and Esc or the same button leaves the mode without changing anything.

#### Scenario: Tick digests
- **GIVEN** selection mode is active
- **WHEN** the user clicks two digests
- **THEN** they are ticked, the title shows "2 selected" and the reading pane "2 digests selected"

#### Scenario: Leave the mode
- **WHEN** the user presses Esc in selection mode
- **THEN** the ticks disappear and no digest is modified

### Requirement: Digests reading pane actions
The system SHALL offer in the digest reading pane toolbar, next to the trash button, the article reader's "Mark as read / unread" button. It acts on the displayed digest or on all selected digests, and is disabled when there are none.

#### Scenario: Put the displayed digest back to unread
- **GIVEN** the displayed digest is read
- **WHEN** the user clicks "Mark as unread" in the pane toolbar
- **THEN** its row takes the unread dot again and it stays displayed

#### Scenario: Several digests
- **GIVEN** three digests selected, one of them unread
- **WHEN** the user clicks "Mark as read" in the pane toolbar
- **THEN** the three are read

### Requirement: Unread digests count
The system SHALL display in the sidebar, on the "Daily digests" entry, the number of unread digests, and no number when all are read.

#### Scenario: A new digest
- **GIVEN** all digests are read
- **WHEN** a digest is produced
- **THEN** the "Daily digests" entry shows 1

#### Scenario: All read
- **WHEN** the user displays the last unread digest
- **THEN** the "Daily digests" entry no longer shows a number

## MODIFIED Requirements

### Requirement: Delete a digest
The system SHALL allow deleting a digest from the digest list, through the trash button above the displayed digest, its context menu, the Delete key or by swiping its row to the left, after confirmation. Deletion MUST be permanent and touches neither the articles nor the date of the last attempt.

#### Scenario: Delete the selected digest
- **GIVEN** two digests are listed and the most recent one is selected
- **WHEN** the user chooses "Delete digest…" then confirms
- **THEN** that digest disappears and the other is displayed in the reading pane

#### Scenario: Swipe a row to the left
- **WHEN** the user swipes a digest's row to the left, chooses the trash then confirms
- **THEN** that digest disappears, even if it was not selected

#### Scenario: Cancel the deletion
- **WHEN** the user cancels the confirmation
- **THEN** the digest stays

#### Scenario: No new automatic digest
- **GIVEN** the day's digest was produced then deleted
- **WHEN** the app stays open the rest of the day
- **THEN** no automatic digest is started again before the next day
