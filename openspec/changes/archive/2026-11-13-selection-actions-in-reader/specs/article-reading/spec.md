# Spec Delta

## MODIFIED Requirements

### Requirement: Reading pane for a multiple selection
The system SHALL, when several articles are selected or in selection mode, display in the reading pane the number of selected articles ("N articles selected") instead of an article. The actions on the selection MUST be in the reading pane toolbar, in the same places as for a single article, and no action bar is displayed under the list.

#### Scenario: Several articles selected
- **WHEN** the user selects three articles
- **THEN** the reading pane displays "3 articles selected", the actions on the selection are active in its toolbar, and nothing covers the list

#### Scenario: Back to a single article
- **GIVEN** three articles are selected with ⌘-click, outside selection mode
- **WHEN** the user clicks a single article without a modifier key
- **THEN** that article is displayed as usual

### Requirement: Pane toolbar without an article
The system SHALL, when the reading pane does not display an article (no article selected, multiple selection or selection mode), keep the reading buttons in place there, like Mail, so that the toolbar does not change layout. With at least one article selected, Keep, Mark and Open in Browser MUST be active and apply to the selection; the other buttons are greyed out.

#### Scenario: Entering selection mode
- **GIVEN** an article is displayed in the reading pane
- **WHEN** the user enables selection mode
- **THEN** the reading buttons stay in place and those of the list do not move

#### Scenario: No article selected
- **WHEN** the reading pane states "No article selected"
- **THEN** the Full Article, Summarize, Keep, Mark, Share and Open in Browser buttons are in place, all greyed out

#### Scenario: Actions of a selection
- **GIVEN** three articles are selected
- **WHEN** the user looks at the reading pane toolbar
- **THEN** Keep, Mark as read and Open in Browser are active, and Full Article, Summarize and Share are greyed out

### Requirement: Title and actions of a selection
The system SHALL, in selection mode, replace the list title with the number of selected articles ("No selection", "1 selected", "N selected") and offer the actions on the selection in the reading pane toolbar. Deleting articles that no longer have a subscription MUST remain available through the context menu and the Delete key. With no article selected, these actions MUST be inactive.

#### Scenario: Three articles checked
- **WHEN** the user checks three articles in selection mode
- **THEN** the list title becomes "3 selected" and the actions are active in the reading pane toolbar

#### Scenario: No selection
- **WHEN** the user enables selection mode without checking any article
- **THEN** the title displays "No selection" and the reading pane actions are inactive

#### Scenario: Delete articles without a subscription
- **GIVEN** two articles whose subscription has been deleted are checked
- **WHEN** the user presses the Delete key or chooses "Delete 2 articles…" in the context menu
- **THEN** the system asks for confirmation before deleting them
