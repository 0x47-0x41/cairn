# Spec Delta

## Purpose

Summarize on demand the article being read with the local AI (Apple Intelligence or Ollama), display this summary at the top of the article and keep it with it.

## ADDED Requirements

### Requirement: Summarize the article being read
The system SHALL offer, in the toolbar of the displayed article, a "Summarize" action that has it summarized in French by the AI engine from the settings (Apple Intelligence or Ollama), from its title and the content provided by the feed, without downloading anything from its site. The action MUST be unavailable without content or while a summary of this article is in progress. No article summary is produced without a request.

#### Scenario: Summarize an article
- **GIVEN** the displayed article has content and no summary yet
- **WHEN** the user chooses "Summarize"
- **THEN** the engine chosen in the settings summarizes the article and the summary is displayed at the top of the article

#### Scenario: Article without content
- **WHEN** the displayed article has no content provided by the feed
- **THEN** the "Summarize" action is unavailable

#### Scenario: No automatic summary
- **WHEN** the user displays an article without choosing "Summarize"
- **THEN** no AI engine is invoked for this article

### Requirement: Summary box
The system SHALL display an article's summary in a box above its content, with the date of the summary and the name of the engine used. During generation, the box MUST show progress; the user can keep reading and switch articles. When the feed's content is short (a simple excerpt), the box MUST indicate that the summary covers the excerpt provided by the feed. The article's content stays displayed below, unchanged.

#### Scenario: During generation
- **WHEN** the user has chosen "Summarize" and the engine has not answered yet
- **THEN** the box shows progress and the article's content stays readable below

#### Scenario: Switch articles during generation
- **GIVEN** the summary of article A is in progress
- **WHEN** the user displays article B then comes back to A once the engine has answered
- **THEN** A's summary is displayed, and B did not receive A's summary

#### Scenario: Short content
- **WHEN** the user summarizes an article whose feed provides only a short excerpt
- **THEN** the box displays "Summary of the excerpt provided by the feed"

### Requirement: Article summary failure
The system SHALL, when the engine fails (Apple Intelligence unavailable, Ollama server unreachable, model missing, timeout), display in the box a message that explains the cause, and MUST let the user retry. A failure MUST NOT erase a summary already kept for this article.

#### Scenario: Ollama unreachable
- **GIVEN** the chosen engine is Ollama and the server does not answer
- **WHEN** the user chooses "Summarize"
- **THEN** the box states that the Ollama server is unreachable and offers to retry

#### Scenario: Regeneration failure
- **GIVEN** the article already has a summary
- **WHEN** the user chooses "Regenerate" and the engine fails
- **THEN** the error message is displayed and the previous summary is kept

### Requirement: Keep the summary with the article
The system SHALL keep an article's summary (text, date, engine) with the article: coming back to the article or relaunching the app MUST display the summary without invoking the engine. The "Regenerate" action replaces the kept summary with a new one. The summary follows the article: it stays with an article kept in a cairn, and it is deleted with the article when the latter is purged or deleted.

#### Scenario: Come back to a summarized article
- **GIVEN** article A has been summarized
- **WHEN** the user displays another article, quits and relaunches the app, then comes back to A
- **THEN** A's summary is displayed immediately, without a new call to the engine

#### Scenario: Regenerate
- **GIVEN** the displayed article has a summary
- **WHEN** the user chooses "Regenerate" and the engine answers
- **THEN** the new summary, with its date and engine, replaces the old one

#### Scenario: Kept article
- **GIVEN** a summarized article is kept in a cairn
- **WHEN** the purge deletes unkept articles older than 30 days
- **THEN** the article and its summary are kept

### Requirement: Hide and delete an article's summary
The system SHALL allow hiding an article's summary (the box shrinks to its header line) and showing it again; this choice MUST apply to the following articles until the user shows the summary again. The system SHALL also allow deleting an article's summary, without confirmation: the box disappears and the "Summarize" action is offered again.

#### Scenario: Hide
- **GIVEN** the displayed article has a summary
- **WHEN** the user hides the summary then displays another summarized article
- **THEN** only the box header and the article's content are visible

#### Scenario: Delete
- **WHEN** the user deletes the displayed article's summary
- **THEN** the box disappears, the summary is no longer kept and the toolbar offers "Summarize"

### Requirement: Lists in summaries
The system SHALL display the Markdown list items ("*", "-", "+") of summaries, both article and daily, as bullets, with an indent per nesting level.

#### Scenario: Bullets
- **WHEN** a summary contains lines starting with "*"
- **THEN** they are displayed as a bulleted list, without the asterisk
