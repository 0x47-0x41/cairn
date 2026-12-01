# Spec Delta

## Purpose

Every day, at the chosen time and with an AI that runs on the machine, summarizes the articles received in the last 24 hours, and keeps these digests for a few days.

## ADDED Requirements

### Requirement: Daily digest time
The system SHALL produce one digest per day at the time set by the user, 8 am by default. The setting MUST be kept on this Mac between launches. The digest is produced while the app is open; no process runs when it is closed.

#### Scenario: Time reached with the app open
- **GIVEN** the digest time is 8 am and no digest has been attempted yet today
- **WHEN** the app is open and it becomes 8 am
- **THEN** a digest is produced within the minute

#### Scenario: Time changed
- **GIVEN** today's digest has not been attempted yet
- **WHEN** the user sets the time to a moment already past today
- **THEN** today's digest is produced without waiting for the next day

#### Scenario: Only one automatic attempt per day
- **GIVEN** today's digest has already been attempted, successfully or not
- **WHEN** the app stays open for the rest of the day
- **THEN** no other automatic digest is started before the next day

### Requirement: Catch-up at launch
The system SHALL produce today's digest at launch when the set time has passed and no digest has been attempted since.

#### Scenario: App closed at the scheduled time
- **GIVEN** the digest time is 8 am and the app was closed at 8 am
- **WHEN** the user launches the app at 10 am
- **THEN** a digest is produced after the launch refresh

#### Scenario: Launch before the time
- **WHEN** the user launches the app at 7 am with the time set to 8 am
- **THEN** no digest is produced at launch

#### Scenario: Several days missed
- **GIVEN** the app stayed closed for three days
- **WHEN** the user launches it after the digest time
- **THEN** a single digest is produced, today's

### Requirement: Digest content
The system SHALL, to produce a digest, first refresh the subscriptions then summarize the articles published in the 24 hours preceding the time of the digest, across all subscriptions. The digest MUST be written in French, group related topics, and be followed by the list of the summarized articles with their title, their source and a link to each.

#### Scenario: Articles of the day
- **GIVEN** five articles were published in the last 24 hours and others before
- **WHEN** the digest is produced
- **THEN** it covers only those five articles, and all five appear in the list that follows it

#### Scenario: Link to an article
- **WHEN** the user clicks an article in a digest's list
- **THEN** the article opens in the browser

#### Scenario: No articles
- **WHEN** no article was published in the last 24 hours at the time of the digest
- **THEN** no digest is created and the AI is not called

### Requirement: AI engine choice
The system SHALL offer two engines that run on the machine: Apple's model built into the system (default) and a local Ollama server whose address (http://localhost:11434 by default) and model name are adjustable. The content of the articles MUST NOT be sent to any other service.

#### Scenario: Apple engine
- **GIVEN** the chosen engine is Apple's and it is available on this Mac
- **WHEN** the digest is produced
- **THEN** it is written by Apple's model, without network access

#### Scenario: Ollama engine
- **GIVEN** the chosen engine is Ollama with the model "llama3.2"
- **WHEN** the digest is produced
- **THEN** it is written by that model via the configured Ollama server

### Requirement: Digest failure
The system SHALL, when the engine is unavailable or fails, save no digest and show a message that says why (for example: Apple Intelligence turned off, Ollama server unreachable, model not found). The failure counts as today's attempt.

#### Scenario: Ollama stopped
- **GIVEN** the chosen engine is Ollama and the server does not respond
- **WHEN** the digest time arrives
- **THEN** a message says the Ollama server is unreachable, no digest is saved, and no new automatic attempt takes place that day

#### Scenario: Apple model unavailable
- **GIVEN** the chosen engine is Apple's and Apple Intelligence is not available on this Mac
- **WHEN** the digest is produced
- **THEN** a message gives the reason and no digest is saved

### Requirement: Generate the digest on demand
The system SHALL offer a "Generate Digest Now" command, in the View menu and as a button in the toolbar of the digest list, that produces a digest right away, even if today's has already been attempted. The menu and the button MUST be disabled while a digest is in progress.

#### Scenario: Retry after failure
- **GIVEN** the 8 am digest failed
- **WHEN** the user chooses "Generate Digest Now" after starting Ollama
- **THEN** a digest is produced and added to the list

#### Scenario: Digest already in progress
- **WHEN** a digest is in progress
- **THEN** the menu command and the toolbar button are disabled

#### Scenario: Digest list button
- **WHEN** the user clicks "Generate a digest" in the toolbar of the digest list
- **THEN** a digest is produced and appears at the top of the list

### Requirement: Search the digests
The system SHALL offer in the digest list a search field, in the same place and with the same shortcut (⌘F) as for articles, that keeps only the digests whose text, or the title or source of one of their articles, contains the term, ignoring case and accents. Changing entry in the sidebar MUST clear the search.

#### Scenario: Search in the text
- **GIVEN** only one digest mentions "tmux"
- **WHEN** the user types "TMUX" in the search field of the digest list
- **THEN** only that digest is listed

#### Scenario: Search on a summarized article
- **WHEN** the user types "emulateur" and a digest lists the article "AWS Émulateur"
- **THEN** that digest is listed

#### Scenario: No results
- **WHEN** no digest contains the term
- **THEN** the list is empty

### Requirement: Highlight the term in the digests
During a search in the digests, the system SHALL highlight the term in the list and in the displayed digest (text, titles and sources of the articles), following the same rule as the search. Each row of the list MUST show under its date a short excerpt around the first occurrence of the term.

#### Scenario: Excerpt in the list
- **WHEN** the user searches "tmux" and a digest mentions it
- **THEN** its row shows a short excerpt around "tmux", with the word highlighted

#### Scenario: Highlight in the displayed digest
- **WHEN** the user searches "emulateur" and opens a digest that lists the article "AWS Émulateur"
- **THEN** "Émulateur" is highlighted in the digest's article list

### Requirement: Display the digests
The system SHALL display, when the user selects the "Daily digests" entry of the sidebar, the list of digests from newest to oldest, each identified by its date and time; the selected digest is shown in the reading pane.

#### Scenario: Open a digest
- **WHEN** the user selects the "Daily digests" entry then a digest
- **THEN** its text and the list of its articles are shown in the reading pane

#### Scenario: No digest
- **WHEN** the user selects the "Daily digests" entry while there is no digest
- **THEN** the list is empty and the pane shows the time of the next digest

### Requirement: Delete a digest
The system SHALL allow deleting a digest from the digest list, via the trash button above the displayed digest, its context menu or the Delete key, after confirmation. The deletion MUST be permanent and affect neither the articles nor the date of the last attempt.

#### Scenario: Delete the selected digest
- **GIVEN** two digests are listed and the newest is selected
- **WHEN** the user chooses "Delete digest…" then confirms
- **THEN** that digest disappears and the other is shown in the reading pane

#### Scenario: Cancel the deletion
- **WHEN** the user cancels the confirmation
- **THEN** the digest stays

#### Scenario: No new automatic digest
- **GIVEN** today's digest was produced then deleted
- **WHEN** the app stays open for the rest of the day
- **THEN** no automatic digest is started again before the next day

### Requirement: Digest retention
The system SHALL delete, at launch and after each new digest, the digests created more than N days ago. N is 7 by default and adjustable between 1 and 90 days; the setting is kept on this Mac.

#### Scenario: Default period
- **GIVEN** the retention period has not been changed
- **WHEN** a digest was created 8 days ago and the app is launched
- **THEN** that digest is deleted, and those of the last 7 days stay

#### Scenario: Extended period
- **GIVEN** the retention period is set to 30 days
- **WHEN** a digest was created 8 days ago and the app is launched
- **THEN** that digest stays

### Requirement: Digest settings
The system SHALL offer a Settings window (⌘,) that lets the user set the digest time, the engine, the Ollama address and model, and the retention period. The Ollama fields MUST be editable only when the Ollama engine is chosen.

#### Scenario: Choose Ollama
- **WHEN** the user chooses the Ollama engine in Settings
- **THEN** the address and model fields become editable, and the next digest uses Ollama

### Requirement: Choose an installed Ollama model
The system SHALL offer the Ollama model in a list of the models installed on the configured server, re-read when Settings opens, when the address changes and on demand. When the server is unreachable, the list MUST keep the current model and show why; a model that is set but absent from the server stays displayed as "not installed".

#### Scenario: Installed models
- **GIVEN** the Ollama server has the models "gemma4:latest" and "llama3.2:latest"
- **WHEN** the user opens the model list
- **THEN** those two models are offered

#### Scenario: Server unreachable
- **GIVEN** the Ollama address does not respond
- **WHEN** the user opens Settings with the Ollama engine
- **THEN** the list offers only the current model and a message says the server is unreachable

#### Scenario: Newly installed model
- **WHEN** the user installs a model then refreshes the list
- **THEN** the new model is offered

### Requirement: Retention period input
The system SHALL present the retention period like the digest time: a label, then a numeric input field with arrows to increase or decrease the value, followed by the unit "days". A value entered outside 1 to 90 MUST be brought back to the nearest bound.

#### Scenario: Direct input
- **WHEN** the user types 30 in the retention field
- **THEN** digests are kept for 30 days

#### Scenario: Out-of-range value
- **WHEN** the user types 200
- **THEN** the value becomes 90
