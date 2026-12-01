# Spec Delta

## ADDED Requirements

### Requirement: Selection mode
The system SHALL offer in the article list toolbar a "Select" button that puts the list in selection mode: each row shows a checkbox, and a click or tap on a row adds it to the selection or removes it. On Mac, ⌘-click and ⇧-click remain available and also switch to selection mode as soon as several articles are selected. Leaving the mode (button or Esc) MUST clear the selection.

#### Scenario: Checking articles
- **GIVEN** the user has enabled selection mode
- **WHEN** they click two articles then the first again
- **THEN** only the second article is selected and checked

#### Scenario: Leaving without action
- **GIVEN** three articles are checked in selection mode
- **WHEN** the user taps "Select" again or presses Esc
- **THEN** selection mode ends and no article remains selected

### Requirement: Title and actions of a selection
The system SHALL, in selection mode on Mac and iPhone, replace the list title with the number of selected articles ("No selection", "1 selected", "N selected") and display under the list the actions that apply to the selection: keep in a cairn, mark as read or unread, open in the browser, and delete when all the selected articles no longer have a subscription. With no article selected, these actions MUST be inactive.

#### Scenario: Three articles checked on Mac
- **WHEN** the user checks three articles in selection mode
- **THEN** the list title becomes "3 selected" and the actions appear under the list

#### Scenario: No selection
- **WHEN** the user enables selection mode without checking any article
- **THEN** the title displays "No selection" and the actions under the list are inactive

## MODIFIED Requirements

### Requirement: Reading pane for a multiple selection
The system SHALL, when several articles are selected, display in the reading pane the number of selected articles ("N articles selected") instead of an article. On iPad, the reading pane also carries the actions that apply to the whole selection; on Mac, they are under the list.

#### Scenario: Several articles selected
- **WHEN** the user selects three articles
- **THEN** the reading pane displays "3 articles selected", and the actions on the selection are offered under the list (Mac) or in the pane (iPad)

#### Scenario: Back to a single article
- **GIVEN** three articles are selected with ⌘-click, outside selection mode
- **WHEN** the user clicks a single article without a modifier key
- **THEN** that article is displayed as usual
