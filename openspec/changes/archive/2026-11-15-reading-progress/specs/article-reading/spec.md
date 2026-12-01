## ADDED Requirements

### Requirement: Reading progress
The system SHALL display under the article header, above its summary, a thin progress bar that follows the scrolling: empty when the top of the article is visible, full when its end is visible. The bar MUST be absent when the article fits entirely in the pane. The progress MUST NOT be remembered: a reopened article is displayed at the top, with an empty bar.

#### Scenario: Scrolling in a long article
- **GIVEN** an article taller than the reading pane is displayed at the top
- **WHEN** the user scrolls to the middle of the article
- **THEN** the progress bar is half filled

#### Scenario: End of the article
- **WHEN** the user scrolls to the end of a long article
- **THEN** the progress bar is full

#### Scenario: With a summary
- **GIVEN** the displayed article has a summary
- **WHEN** the user scrolls the article
- **THEN** the progress bar is between the header and the summary

#### Scenario: Short article
- **WHEN** the displayed article fits entirely in the pane
- **THEN** no progress bar is displayed

#### Scenario: Reopening an article
- **GIVEN** the user has read half of a long article then opened another one
- **WHEN** they reopen the first article
- **THEN** the article is displayed at the top and the bar is empty
