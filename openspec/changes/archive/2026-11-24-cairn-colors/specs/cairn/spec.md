# Spec Delta

## ADDED Requirements

### Requirement: Cairn color
The system SHALL let the user give a cairn a color among red, orange, yellow, green, blue, purple and gray, or none, from its context menu in the sidebar. A cairn without a color MUST keep the accent color. The cairn symbol in the sidebar and the "kept" mark of an article row MUST take the color of the article's cairn.

#### Scenario: Choose a color
- **GIVEN** a cairn "Work" without a color
- **WHEN** the user chooses Color > Blue in the context menu of "Work"
- **THEN** the symbol of "Work" in the sidebar becomes blue, and so does the "kept" mark of the articles of "Work" in the list

#### Scenario: Two cairns
- **GIVEN** "Work" is blue and "Recipes" is green
- **WHEN** the "All articles" list contains a kept article from each
- **THEN** the mark of one is blue and that of the other green

#### Scenario: Remove the color
- **WHEN** the user chooses Color > No color for "Work"
- **THEN** its symbol and its marks go back to the accent color

#### Scenario: Selected row
- **GIVEN** a kept article in a blue cairn
- **WHEN** its row is selected
- **THEN** its "kept" mark is white, readable on the highlight

#### Scenario: Cairn selected in the sidebar
- **GIVEN** a blue cairn
- **WHEN** the user selects that cairn in the sidebar
- **THEN** its symbol is white, readable on the highlight

#### Scenario: Menu swatches
- **WHEN** the user opens the Color submenu of a cairn
- **THEN** each color is preceded by a swatch of that color

#### Scenario: Moved article
- **GIVEN** an article kept in "Work", blue
- **WHEN** the user moves it to "Recipes", green
- **THEN** its mark becomes green

#### Scenario: Other Mac
- **WHEN** the user colors a cairn on a Mac synced through iCloud
- **THEN** the cairn takes the same color on the other Mac
