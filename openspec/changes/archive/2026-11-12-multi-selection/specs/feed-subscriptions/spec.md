# Spec Delta

## ADDED Requirements

### Requirement: Select multiple subscriptions
The system SHALL allow selecting several subscriptions in the sidebar (⌘-click, ⇧-click) and then list their articles together, from newest to oldest, as for a folder. Only subscriptions can be selected together: adding another entry ("All articles", folder, cairn, tag, "Digests") to the selection MUST replace it with that single entry.

#### Scenario: Two subscriptions selected
- **WHEN** the user selects a subscription then ⌘-clicks a second one
- **THEN** the articles of both subscriptions are listed together from newest to oldest, and no others

#### Scenario: Adding an entry that is not a subscription
- **GIVEN** two subscriptions are selected
- **WHEN** the user ⌘-clicks a folder
- **THEN** only that folder is selected

#### Scenario: Multi-selection not remembered
- **GIVEN** two subscriptions are selected
- **WHEN** the user quits then relaunches the app
- **THEN** the last entry selected alone before this selection is displayed

### Requirement: Move multiple subscriptions
The system SHALL allow moving the selected subscriptions at once to a folder or to the root, through the "Move to" context menu or by dragging the selection onto a folder.

#### Scenario: Move through the menu
- **GIVEN** three subscriptions are selected
- **WHEN** the user chooses "Move to" then the folder "Cloud" in the context menu of one of them
- **THEN** the three subscriptions are in "Cloud"

#### Scenario: Move by dragging
- **GIVEN** two subscriptions are selected
- **WHEN** the user drags one of them onto the folder "Blogs"
- **THEN** the two subscriptions are in "Blogs"

### Requirement: Delete multiple subscriptions
The system SHALL allow deleting the selected subscriptions at once after a single confirmation, which states their number. Each subscription is deleted like a single subscription: its unkept articles are deleted, its kept articles retained.

#### Scenario: Delete three subscriptions
- **GIVEN** three subscriptions are selected
- **WHEN** the user chooses "Delete 3 subscriptions…" then confirms
- **THEN** the three subscriptions and their unkept articles are deleted, their kept articles stay in their cairn, and "All articles" is displayed
