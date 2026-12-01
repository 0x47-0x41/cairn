# article-summary Specification

## Purpose

Summarize the article being viewed on demand with the AI engine from the settings (Apple Intelligence, Ollama, Claude Code or Claude API), display that summary at the top of the article and keep it with the article.

## Requirements

### Requirement: Summarize the viewed article
The system SHALL offer, in the toolbar of the displayed article, a "Summarize" action that has it summarized, in the interface language (French or English), by the AI engine from the settings (Apple Intelligence, Ollama, Claude Code or Claude API), from its title and its full text when that has been loaded, otherwise from the content provided by the feed. The summary itself MUST NOT download anything from the article's site. The action MUST be unavailable without content or while a summary of that article is in progress. No article summary is produced without a request.

#### Scenario: Summarize an article
- **GIVEN** the displayed article has content and no summary yet
- **WHEN** the user chooses "Summarize"
- **THEN** the engine chosen in the settings summarizes the article and the summary is displayed at the top of the article

#### Scenario: Summarize a full article
- **GIVEN** the full text of the article has been loaded
- **WHEN** the user chooses "Summarize"
- **THEN** the summary covers the full text, not the feed excerpt

#### Scenario: Article without content
- **WHEN** the displayed article has neither feed-provided content nor full text
- **THEN** the "Summarize" action is unavailable

#### Scenario: No automatic summary
- **WHEN** the user displays an article without choosing "Summarize"
- **THEN** no AI engine is called for that article

#### Scenario: Summarize with a Claude engine
- **GIVEN** the chosen engine is Claude Code or Claude (API)
- **WHEN** the user chooses "Summarize"
- **THEN** the summary is written by Claude and the box shows the name of that engine

#### Scenario: Summary in the interface language
- **GIVEN** the interface is in English
- **WHEN** the user chooses "Summarize" on an article written in French
- **THEN** the engine is instructed to summarize in English

### Requirement: Summary box
The system SHALL display an article's summary in a box above its content, with the date of the summary and the name of the engine used. During generation, the box MUST show progress; the user can keep reading and switch articles. When the summary was made from short feed content (a mere excerpt) and not from the full text, the box MUST state that the summary covers the excerpt provided by the feed. The article content stays displayed below, unchanged.

#### Scenario: During generation
- **WHEN** the user has chosen "Summarize" and the engine has not responded yet
- **THEN** the box shows progress and the article content stays readable below

#### Scenario: Switching article during generation
- **GIVEN** the summary of article A is in progress
- **WHEN** the user displays article B then returns to A once the engine has responded
- **THEN** the summary of A is displayed, and B did not receive the summary of A

#### Scenario: Short content
- **WHEN** the user summarizes an article whose feed provides only a short excerpt and whose full text is not loaded
- **THEN** the box states "Summary of the excerpt provided by the feed"

#### Scenario: Summary of the full text
- **WHEN** the user summarizes an article whose full text is loaded
- **THEN** the box does not mention an excerpt

### Requirement: Article summary failure
The system SHALL, when the engine fails (Apple Intelligence unavailable, Ollama server unreachable, model missing, timeout), display in the box a message that explains the cause, and MUST let the user retry. A failure MUST NOT erase a summary already kept for that article.

#### Scenario: Ollama unreachable
- **GIVEN** the chosen engine is Ollama and the server does not respond
- **WHEN** the user chooses "Summarize"
- **THEN** the box states that the Ollama server is unreachable and offers to retry

#### Scenario: Regeneration failure
- **GIVEN** the article already has a summary
- **WHEN** the user chooses "Regenerate" and the engine fails
- **THEN** the error message is displayed and the previous summary is kept

### Requirement: Keep the summary with the article
The system SHALL keep an article's summary (text, date, engine) with the article: returning to the article or relaunching the app MUST display the summary without calling the engine. The "Regenerate" action replaces the kept summary with a new one. The summary follows the article: it stays with an article kept in a cairn, and it is deleted with the article when the article is purged or deleted.

#### Scenario: Return to a summarized article
- **GIVEN** article A has been summarized
- **WHEN** the user displays another article, quits and relaunches the app, then returns to A
- **THEN** the summary of A is displayed immediately, without a new call to the engine

#### Scenario: Regenerate
- **GIVEN** the displayed article has a summary
- **WHEN** the user chooses "Regenerate" and the engine responds
- **THEN** the new summary, with its date and its engine, replaces the old one

#### Scenario: Kept article
- **GIVEN** a summarized article is kept in a cairn
- **WHEN** the purge deletes the unkept articles older than 30 days
- **THEN** the article and its summary are kept

### Requirement: Hide and delete an article's summary
The system SHALL allow hiding an article's summary (the box shrinks to its header line) and showing it again; that choice MUST apply to the following articles until the user shows the summary again. The system SHALL also allow deleting an article's summary, without confirmation: the box disappears and the "Summarize" action is offered again.

#### Scenario: Hide
- **GIVEN** the displayed article has a summary
- **WHEN** the user hides the summary then displays another summarized article
- **THEN** only the box header and the article content are visible

#### Scenario: Delete
- **WHEN** the user deletes the summary of the displayed article
- **THEN** the box disappears, the summary is no longer kept and the toolbar offers "Summarize"

### Requirement: Lists in summaries
The system SHALL display the Markdown list items ("*", "-", "+") of summaries, for articles and daily ones alike, as bullets, with an indent per nesting level.

#### Scenario: Bullets
- **WHEN** a summary contains lines starting with "*"
- **THEN** they are displayed as a bulleted list, without the asterisk
