# Spec Delta

## MODIFIED Requirements

### Requirement: Title and actions of a selection
The system SHALL, in selection mode, replace the list title with the number of selected articles ("No selection", "1 selected", "N selected") and display under the list the actions that apply to the selection: keep in a cairn, mark as read or unread, open in the browser, and delete when all the selected articles no longer have a subscription. With no article selected, these actions MUST be inactive.

#### Scenario: Three articles checked
- **WHEN** the user checks three articles in selection mode
- **THEN** the list title becomes "3 selected" and the actions appear under the list

#### Scenario: No selection
- **WHEN** the user enables selection mode without checking any article
- **THEN** the title displays "No selection" and the actions under the list are inactive
