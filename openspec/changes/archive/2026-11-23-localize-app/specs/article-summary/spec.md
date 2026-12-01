# Spec Delta

## MODIFIED Requirements

### Requirement: Summarize the viewed article
The system SHALL offer, in the toolbar of the displayed article, a "Summarize" action that has it summarized, in the interface language (French or English), by the AI engine from the settings (Apple Intelligence, Ollama, Claude Code or Claude API), from its title and its full text when it has been loaded, otherwise from the content provided by the feed. The summary itself MUST NOT download anything from the article's site. The action MUST be unavailable without content or while a summary of this article is in progress. No article summary is produced without a request.

#### Scenario: Summarize an article
- **GIVEN** the displayed article has content and no summary yet
- **WHEN** the user chooses "Summarize"
- **THEN** the engine chosen in the settings summarizes the article and the summary is shown at the top of the article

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

#### Scenario: Summarize with a Claude engine
- **GIVEN** the chosen engine is Claude Code or Claude (API)
- **WHEN** the user chooses "Summarize"
- **THEN** the summary is written by Claude and the box shows the name of that engine

#### Scenario: Summary in the interface language
- **GIVEN** the interface is in English
- **WHEN** the user chooses "Summarize" on an article written in French
- **THEN** the engine is instructed to summarize in English
