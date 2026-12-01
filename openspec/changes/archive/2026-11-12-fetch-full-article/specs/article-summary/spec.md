# Spec Delta

## MODIFIED Requirements

### Requirement: Summarize the viewed article
The system SHALL offer, in the toolbar of the displayed article, a "Summarize" action that has it summarized in French by the AI engine from Settings (Apple Intelligence or Ollama), from its title and its full text when it has been loaded, otherwise from the content provided by the feed. The summary itself MUST NOT download anything from the article's site. The action MUST be unavailable without content or while a summary of this article is in progress. No article summary is produced without a request.

#### Scenario: Summarize an article
- **GIVEN** the displayed article has content and no summary yet
- **WHEN** the user chooses "Summarize"
- **THEN** the engine chosen in Settings summarizes the article and the summary is displayed at the top of the article

#### Scenario: Summarize a full article
- **GIVEN** the article's full text has been loaded
- **WHEN** the user chooses "Summarize"
- **THEN** the summary covers the full text, not the feed excerpt

#### Scenario: Article without content
- **WHEN** the displayed article has neither feed-provided content nor full text
- **THEN** the "Summarize" action is unavailable

#### Scenario: No automatic summary
- **WHEN** the user displays an article without choosing "Summarize"
- **THEN** no AI engine is called for this article

### Requirement: Summary box
The system SHALL display an article's summary in a box above its content, with the summary date and the name of the engine used. During generation, the box MUST show progress; the user can keep reading and switch articles. When the summary was made from short feed content (a mere excerpt) and not from the full text, the box MUST indicate that the summary covers the excerpt provided by the feed. The article's content stays displayed below, unchanged.

#### Scenario: During generation
- **WHEN** the user has chosen "Summarize" and the engine has not yet responded
- **THEN** the box shows progress and the article's content remains readable below

#### Scenario: Switching articles during generation
- **GIVEN** the summary of article A is in progress
- **WHEN** the user displays article B then comes back to A once the engine has responded
- **THEN** A's summary is displayed, and B did not receive A's summary

#### Scenario: Short content
- **WHEN** the user summarizes an article whose feed only provides a short excerpt and whose full text is not loaded
- **THEN** the box shows "Summary of the excerpt provided by the feed"

#### Scenario: Summary of the full text
- **WHEN** the user summarizes an article whose full text is loaded
- **THEN** the box does not mention an excerpt
