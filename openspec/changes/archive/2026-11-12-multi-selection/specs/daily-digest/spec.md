# Spec Delta

## ADDED Requirements

### Requirement: Delete several digests
The system SHALL allow selecting several digests (⌘-click, ⇧-click, ⌘A) and deleting them at once, through the context menu, the Delete key or the trash button, after a single confirmation that states their number. When several digests are selected, the reading pane MUST display "N digests selected" instead of a digest.

#### Scenario: Delete three digests
- **GIVEN** three digests are selected
- **WHEN** the user presses Delete then confirms "Delete 3 digests?"
- **THEN** the three digests are deleted and the most recent of the remaining digests is displayed

#### Scenario: Reading pane
- **WHEN** the user selects two digests
- **THEN** the reading pane displays "2 digests selected" and the trash button deletes both
