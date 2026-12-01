## ADDED Requirements

### Requirement: Article inspector
The system SHALL show the note and tags of the article being read in an inspector to the right of the reading pane, and not below the article. The inspector MUST open and close through a button in the reading pane toolbar and through a command in the View menu, and its open or closed state MUST be kept between launches. It is open by default.

#### Scenario: Kept article
- **GIVEN** the inspector is open
- **WHEN** the user reads a kept article
- **THEN** the inspector shows its cairn, the date it was kept, its notes under the title "Notes" and its tags

#### Scenario: Unkept article
- **GIVEN** the inspector is open
- **WHEN** the user reads an unkept article
- **THEN** the inspector says the article must be kept to add notes and tags to it, and offers to keep it

#### Scenario: Close the inspector
- **WHEN** the user closes the inspector then relaunches the application
- **THEN** the inspector is closed and the article takes the full width of the reading pane

#### Scenario: Change cairn from the inspector
- **GIVEN** the cairns "Personal" and "Work" exist and the article is kept in "Personal"
- **WHEN** the user chooses "Work" in the inspector
- **THEN** the article moves to "Work" with its notes and tags

#### Scenario: Tags as capsules
- **WHEN** the user adds the tag "swift" in the inspector
- **THEN** "swift" appears as a capsule in system colors, with a button to remove it
