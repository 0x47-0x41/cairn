# Spec Delta

## ADDED Requirements

### Requirement: Estimated reading time
The system SHALL show the estimated reading time of an article in its header and in its list row, computed from its readable text (the full text if loaded, otherwise the feed content) at 230 words per minute, rounded to the nearest minute and at least 1 minute. An article without text MUST NOT show a time.

#### Scenario: Fourteen-minute article
- **GIVEN** an article of 3,200 words
- **WHEN** the user selects it
- **THEN** its header shows "· 14 min read" after the date, and its list row shows "14 min" with the stopwatch icon next to the source

#### Scenario: Place in the list
- **WHEN** an article's row shows its reading time
- **THEN** it follows the source name, with a stopwatch icon, and the relative date stays alone on the right

#### Scenario: Very short article
- **GIVEN** an article of a few words
- **WHEN** it is displayed
- **THEN** its reading time is 1 minute

#### Scenario: Article without content
- **GIVEN** an article for which the feed provides no text
- **WHEN** it is displayed
- **THEN** neither the header nor the list row shows a reading time

#### Scenario: Full text loaded
- **GIVEN** an article for which the feed gives only an excerpt
- **WHEN** the user loads the full text
- **THEN** the reading time is recomputed on the full text

#### Scenario: Localized label
- **WHEN** the application is in French
- **THEN** the header shows "min de lecture" instead of "min read"
