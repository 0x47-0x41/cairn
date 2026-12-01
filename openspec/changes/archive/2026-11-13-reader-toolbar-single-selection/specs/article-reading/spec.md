# Spec Delta

## MODIFIED Requirements

### Requirement: Pane toolbar without an article
The system SHALL, when the reading pane does not display an article (no article selected, multiple selection or selection mode), keep the reading buttons in place there, like Mail, so that the toolbar does not change layout. With at least one article selected, Keep, Mark and Open in browser MUST be active and apply to the selection; Share MUST be active when a single article is selected; the other buttons are grayed out.

#### Scenario: Enter selection mode
- **GIVEN** an article is displayed in the reading pane
- **WHEN** the user turns on selection mode
- **THEN** the reading buttons stay in place and those of the list do not move

#### Scenario: No article selected
- **WHEN** the reading pane shows "No article selected"
- **THEN** the Full article, Summarize, Keep, Mark, Share and Open in browser buttons are in place, all grayed out

#### Scenario: Actions of a selection
- **GIVEN** three articles are selected
- **WHEN** the user looks at the reading pane toolbar
- **THEN** Keep, Mark as read and Open in browser are active, and Full article, Summarize and Share are grayed out

#### Scenario: A single article checked
- **GIVEN** selection mode is on and a single article is checked
- **WHEN** the user chooses Share in the reading pane toolbar
- **THEN** the share sheet opens with that article's title and link

### Requirement: Read / unread state
The system SHALL mark an article as read when the user selects it themselves (click or keyboard) and it is the only selected article, and MUST allow manually setting it back to unread or to read, or marking all articles of the current list as read. An article selected automatically (remembered selection) or part of a multiple selection of articles MUST be displayed or selected without its read state changing.

#### Scenario: Reading an article
- **WHEN** the user selects an unread article themselves
- **THEN** the article is marked read and the unread count of its subscription decreases

#### Scenario: Automatic selection
- **WHEN** a remembered unread article is selected again when opening an entry or at launch
- **THEN** it is displayed and stays unread

#### Scenario: "Unread" filter and automatic selection
- **WHEN** the "Unread" filter is active and the remembered unread article is selected again when opening the entry
- **THEN** it stays unread and visible in the list, and no other article is marked read

#### Scenario: Mark all as read
- **WHEN** the user chooses "Mark all as read" on the current list
- **THEN** all articles of that list become read

#### Scenario: Multiple selection
- **WHEN** the user selects three unread articles with ⌘-click
- **THEN** all three stay unread

#### Scenario: Toggle the displayed article
- **GIVEN** the displayed article is read
- **WHEN** the user chooses "Mark as unread" in the toolbar, then the same button, now "Mark as read"
- **THEN** the article becomes unread again, then read again
