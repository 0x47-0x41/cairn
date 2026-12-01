## MODIFIED Requirements

### Requirement: Pane toolbar without an article
The system SHALL, when the reading pane does not display an article (no article selected, multiple selection or selection mode), keep the reading buttons in place, like Mail. With at least one article selected, Keep, Mark and Open in browser MUST be enabled and apply to the selection; Share MUST be enabled for a single selected article; the other buttons, including the inspector, are disabled.

#### Scenario: Enter selection mode
- **GIVEN** an article is displayed in the reading pane
- **WHEN** the user turns on selection mode
- **THEN** the reading buttons stay in place and those of the list do not move

#### Scenario: No article selected
- **WHEN** the reading pane says "No article selected"
- **THEN** the Full article, Summarize, Keep, Mark, Share, Open in browser and Inspector buttons are in place, all disabled

#### Scenario: Actions of a selection
- **GIVEN** three articles are selected
- **WHEN** the user looks at the reading pane toolbar
- **THEN** Keep, Mark as read and Open in browser are enabled, and Full article, Summarize, Share and Inspector are disabled

#### Scenario: A single article ticked
- **GIVEN** selection mode is active and a single article is ticked
- **WHEN** the user chooses Share in the reading pane toolbar
- **THEN** the share sheet opens with that article's title and link
