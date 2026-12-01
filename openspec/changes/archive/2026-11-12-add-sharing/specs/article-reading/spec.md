# Spec Delta

## MODIFIED Requirements

### Requirement: Pane toolbar without an article
The system SHALL, when the reading pane does not display an article (no article selected, multiple selection or selection mode), keep the reading buttons greyed out there, like Mail, so that the toolbar does not change layout. These buttons are: Summarize, Keep, Mark as unread, Share and Open in browser.

#### Scenario: Entering selection mode
- **GIVEN** an article is displayed in the reading pane
- **WHEN** the user enables selection mode
- **THEN** the reading buttons stay in place, greyed out, and those of the list do not move
