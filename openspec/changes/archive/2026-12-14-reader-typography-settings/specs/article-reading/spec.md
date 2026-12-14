# Spec Delta

## ADDED Requirements

### Requirement: Article typography
The system SHALL let the user choose, from the "Display" section of Settings, the font of the article content — the system sans-serif or a serif face — and the width of the text column, within a minimum and a maximum. The choices MUST apply to the article content, MUST NOT change the article title or the source and date line, and MUST be kept from one launch to the next.

#### Scenario: Choose a serif font
- **GIVEN** an article whose content is displayed in the system font
- **WHEN** the user chooses the serif font in the "Display" section of Settings
- **THEN** the article content is displayed in the serif face, while the title and the source and date line keep the system font

#### Scenario: Widen the column
- **GIVEN** the text column at its default width
- **WHEN** the user increases the column width
- **THEN** the content column becomes wider, up to the maximum width, and the control stops at that maximum

#### Scenario: Narrow the column
- **GIVEN** the text column at its default width
- **WHEN** the user decreases the column width
- **THEN** the content column becomes narrower, down to the minimum width, and the control stops at that minimum

#### Scenario: Reset to the defaults
- **GIVEN** a serif font and a column width away from the default
- **WHEN** the user uses the reset controls of the two settings
- **THEN** the content goes back to the system font and the default column width

#### Scenario: Kept across launches
- **WHEN** the user restarts Cairn
- **THEN** the article content uses the font and the column width chosen before the restart

#### Scenario: Included in the backup
- **GIVEN** a backup written while a serif font and a widened column were chosen
- **WHEN** the user restores that backup
- **THEN** the reading pane uses the backed-up font and column width
