# Spec Delta

## ADDED Requirements

### Requirement: Select several articles
The system SHALL allow selecting several articles in any article list with the standard Mac gestures: ⌘-click to add or remove an article, ⇧-click or ⇧-arrow to extend the selection, ⌘A to select all. An action chosen from the context menu of a selected article MUST apply to the whole selection; on an unselected article, it applies only to that article.

#### Scenario: Selection with ⌘-click
- **GIVEN** an article is selected
- **WHEN** the user ⌘-clicks two other articles
- **THEN** the three articles are selected

#### Scenario: Select all
- **WHEN** the user presses ⌘A in a list of twenty articles
- **THEN** the twenty articles are selected

#### Scenario: Context menu on the selection
- **GIVEN** three articles are selected
- **WHEN** the user right-clicks one of them and chooses an action
- **THEN** the action applies to the three articles

#### Scenario: Context menu outside the selection
- **GIVEN** three articles are selected
- **WHEN** the user right-clicks a fourth article and chooses an action
- **THEN** the action applies only to that fourth article

### Requirement: Reading pane for a multiple selection
The system SHALL, when several articles are selected, display in the reading pane the number of selected articles ("N articles selected") instead of an article, with the actions that apply to the whole selection.

#### Scenario: Several articles selected
- **WHEN** the user selects three articles
- **THEN** the reading pane displays "3 articles selected" and the actions on the selection

#### Scenario: Back to a single article
- **GIVEN** three articles are selected
- **WHEN** the user clicks a single article without a modifier key
- **THEN** that article is displayed as usual

### Requirement: Mark several articles as read or unread
The system SHALL allow marking the whole selection as read or unread. When at least one article in the selection is unread, the offered action MUST be "Mark as read"; otherwise "Mark as unread".

#### Scenario: Partly unread selection
- **GIVEN** two read articles and one unread article are selected
- **WHEN** the user chooses "Mark as read"
- **THEN** the three articles are read

#### Scenario: Fully read selection
- **GIVEN** three read articles are selected
- **WHEN** the user chooses "Mark as unread"
- **THEN** the three articles become unread again and the counters increase by three

### Requirement: Open several articles in the browser
The system SHALL allow opening the link of each selected article in the default browser. Beyond 10 articles, the system MUST ask for confirmation before opening them.

#### Scenario: Open three articles
- **WHEN** the user chooses "Open in browser" with three articles selected
- **THEN** the three links open in the browser

#### Scenario: Open many articles
- **WHEN** the user chooses "Open in browser" with fifteen articles selected
- **THEN** the system asks for confirmation before opening the fifteen links

### Requirement: Multiple selection not remembered
The system MUST NOT remember a multi-selection, neither per entry nor from one launch to the next: only a single-article selection is remembered. Leaving an entry with several articles selected MUST leave its memory as it was before the multi-selection.

#### Scenario: Return to the entry
- **GIVEN** the user had article A selected in a subscription, then selected three articles
- **WHEN** they open another entry then come back to that subscription
- **THEN** only article A is selected

## MODIFIED Requirements

### Requirement: Read / unread state
The system SHALL mark an article as read when the user selects it themselves (click or keyboard) and it is the only selected article, and MUST allow putting it back to unread manually or marking all articles in the current list as read. An article selected automatically (default or remembered selection) or part of a selection of several articles MUST be displayed or selected without its read state changing.

#### Scenario: Reading an article
- **WHEN** the user themselves selects an unread article
- **THEN** the article is marked read and the unread counter of its subscription decreases

#### Scenario: Automatic selection
- **WHEN** an unread article is selected automatically when an entry is opened or at launch
- **THEN** it is displayed and stays unread

#### Scenario: "Unread only" filter and automatic selection
- **WHEN** the "Unread only" filter is active and the first article is selected automatically
- **THEN** it stays unread and visible in the list, and no other article is marked read

#### Scenario: Mark all as read
- **WHEN** the user chooses "Mark all as read" on the current list
- **THEN** all articles in that list become read

#### Scenario: Multi-selection
- **WHEN** the user selects three unread articles with ⌘-click
- **THEN** the three stay unread
