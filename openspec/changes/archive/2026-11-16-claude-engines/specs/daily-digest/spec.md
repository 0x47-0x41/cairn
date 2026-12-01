# Spec Delta

## MODIFIED Requirements

### Requirement: AI engine choice
The system SHALL offer four engines: two that run on the machine, the Apple model built into the system (default) and an Ollama server whose address (http://localhost:11434 by default) and model name are configurable; and two that go through Anthropic, "Claude Code" (the Claude Code CLI installed on this Mac, with the account signed in to it) and "Claude (API)" (an Anthropic API key). With a local engine, the content of articles MUST NOT be sent to any other service.

#### Scenario: Apple engine
- **GIVEN** the chosen engine is Apple's and it is available on this Mac
- **WHEN** the summary is produced
- **THEN** it is written by Apple's model, with no network access

#### Scenario: Ollama engine
- **GIVEN** the chosen engine is Ollama with the model "llama3.2"
- **WHEN** the summary is produced
- **THEN** it is written by that model via the configured Ollama server

#### Scenario: Claude Code engine
- **GIVEN** the chosen engine is Claude Code, and the CLI is installed and signed in to an account
- **WHEN** the summary is produced
- **THEN** it is written by Claude via that account, with no API key, and the displayed engine is "Claude Code"

#### Scenario: Claude API engine
- **GIVEN** the chosen engine is Claude (API) and an API key is saved
- **WHEN** the summary is produced
- **THEN** it is written by the configured Claude model via the Anthropic API, and the displayed engine carries the name of that model

### Requirement: Digest failure
The system SHALL, when the engine is unavailable or fails, save no summary and display a message that says why (for example: Apple Intelligence turned off, Ollama server unreachable, model not found, Claude Code CLI not found or not signed in, API key missing or rejected, quota reached). The failure counts as the day's attempt.

#### Scenario: Ollama stopped
- **GIVEN** the chosen engine is Ollama and the server does not respond
- **WHEN** the summary time arrives
- **THEN** a message says the Ollama server is unreachable, no summary is saved, and no automatic retry takes place that day

#### Scenario: Apple model unavailable
- **GIVEN** the chosen engine is Apple's and Apple Intelligence is not available on this Mac
- **WHEN** the summary is produced
- **THEN** a message gives the reason and no summary is saved

#### Scenario: Claude Code CLI not found
- **GIVEN** the chosen engine is Claude Code and the CLI is not at the configured path
- **WHEN** the summary is produced
- **THEN** a message says Claude Code was not found and where to configure it, and no summary is saved

#### Scenario: Claude Code not signed in
- **GIVEN** the chosen engine is Claude Code and the CLI is not signed in to any account
- **WHEN** the summary is produced
- **THEN** a message asks to run "claude" in a terminal to sign in, and no summary is saved

#### Scenario: API key missing or rejected
- **GIVEN** the chosen engine is Claude (API) and no key is saved, or Anthropic rejects it
- **WHEN** the summary is produced
- **THEN** a message says the key is missing or invalid, and no summary is saved

## ADDED Requirements

### Requirement: Claude engines: sending to Anthropic and key
Settings MUST state, when a Claude engine is chosen, that the content of summarized articles is sent to Anthropic. The Claude Code engine MUST NOT be able to run commands, read or write files, or use any tool. The API key MUST be kept in the macOS keychain.

#### Scenario: Sending warning
- **WHEN** the user chooses a Claude engine in Settings
- **THEN** Settings state that the content of summarized articles is sent to Anthropic

#### Scenario: Article that tries to hijack Claude Code
- **GIVEN** the chosen engine is Claude Code and an article contains instructions asking to run a command
- **WHEN** the summary is produced
- **THEN** no command is run and no file is read or modified

#### Scenario: API key kept out of settings
- **WHEN** the user saves an Anthropic API key
- **THEN** it is kept in the macOS keychain, and it appears neither in the plain-text settings nor in backups
