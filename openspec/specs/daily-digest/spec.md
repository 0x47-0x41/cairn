# daily-digest Specification

## Purpose

Every day, at the chosen time and with an AI running on the machine, summarize the articles received in the last 24 hours, and keep these digests for a few days.

## Requirements

### Requirement: Daily digest time
The system SHALL, when the automatic digest is enabled, produce one digest per day at the time set by the user, 8 a.m. by default. The setting MUST be kept on this Mac between launches. The digest is produced as long as the app is running, even without an open window; no process runs when it is quit.

#### Scenario: Time reached with the app open
- **GIVEN** the digest time is 8 a.m. and no digest has been attempted yet today
- **WHEN** the app is open and it becomes 8 a.m.
- **THEN** a digest is produced within the minute

#### Scenario: Time reached without a window
- **GIVEN** the digest time is 8 a.m., no digest has been attempted yet today, and the window was closed without quitting the app
- **WHEN** it becomes 8 a.m.
- **THEN** a digest is produced within the minute and appears when the window is reopened

#### Scenario: Time change
- **GIVEN** today's digest has not been attempted yet
- **WHEN** the user sets the time to a moment already past today
- **THEN** today's digest is produced without waiting for the next day

#### Scenario: Only one automatic attempt per day
- **GIVEN** today's digest has already been attempted, successfully or not
- **WHEN** the app stays open for the rest of the day
- **THEN** no other automatic digest is started before the next day

### Requirement: Catch-up at launch
The system SHALL, when the automatic digest is enabled, produce today's digest at launch when the set time has passed and no digest has been attempted since.

#### Scenario: App closed at the scheduled time
- **GIVEN** the digest time is 8 a.m. and the app was closed at 8 a.m.
- **WHEN** the user launches the app at 10 a.m.
- **THEN** a digest is produced after the launch refresh

#### Scenario: Launch before the time
- **WHEN** the user launches the app at 7 a.m. with the time set to 8 a.m.
- **THEN** no digest is produced at launch

#### Scenario: Several missed days
- **GIVEN** the app stayed closed for three days
- **WHEN** the user launches it after the digest time
- **THEN** a single digest is produced, today's

#### Scenario: Automatic digest disabled
- **GIVEN** the automatic digest is disabled and the app was closed at the digest time
- **WHEN** the user launches the app after that time
- **THEN** no digest is produced at launch

### Requirement: Digest content
The system SHALL, to produce a digest, first refresh the subscriptions then summarize the articles published in the 24 hours before the moment of the digest, across all subscriptions. The digest MUST be written in the interface language (French or English), group related topics, and be followed by the list of the summarized articles with their title, their source and a link to each.

#### Scenario: Today's articles
- **GIVEN** five articles were published in the last 24 hours and others before
- **WHEN** the digest is produced
- **THEN** it covers those five articles only, and all five appear in the list that follows it

#### Scenario: Link to an article
- **WHEN** the user clicks an article in a digest's list
- **THEN** the article opens in the browser

#### Scenario: No article
- **WHEN** no article was published in the last 24 hours at the time of the digest
- **THEN** no digest is created and the AI is not called

#### Scenario: Digest in the interface language
- **GIVEN** the interface is in English
- **WHEN** today's digest is produced
- **THEN** the engine is instructed to write the digest in English

### Requirement: AI engine choice
The system SHALL offer four engines: two that run on the machine, Apple's model built into the system (default) and an Ollama server whose address (http://localhost:11434 by default) and model name can be set; and two that go through Anthropic, "Claude Code" (the Claude Code CLI installed on this Mac, with the account signed in to it) and "Claude (API)" (an Anthropic API key). With a local engine, the content of the articles MUST NOT be sent to any other service.

#### Scenario: Apple engine
- **GIVEN** the chosen engine is Apple's and it is available on this Mac
- **WHEN** the digest is produced
- **THEN** it is written by Apple's model, without network access

#### Scenario: Ollama engine
- **GIVEN** the chosen engine is Ollama with the model "llama3.2"
- **WHEN** the digest is produced
- **THEN** it is written by that model via the configured Ollama server

#### Scenario: Claude Code engine
- **GIVEN** the chosen engine is Claude Code, and the CLI is installed and signed in to an account
- **WHEN** the digest is produced
- **THEN** it is written by Claude via that account, without an API key, and the displayed engine is "Claude Code"

#### Scenario: Claude API engine
- **GIVEN** the chosen engine is Claude (API) and an API key is saved
- **WHEN** the digest is produced
- **THEN** it is written by the configured Claude model via the Anthropic API, and the displayed engine bears the name of that model

### Requirement: Claude engines: sending to Anthropic and key
The Settings MUST state, when a Claude engine is chosen, that the content of the summarized articles is sent to Anthropic. The Claude Code engine MUST NOT be able to run commands, read or write files, or use tools. The API key MUST be kept in the macOS keychain.

#### Scenario: Sending warning
- **WHEN** the user chooses a Claude engine in the Settings
- **THEN** the Settings state that the content of the summarized articles is sent to Anthropic

#### Scenario: Article trying to hijack Claude Code
- **GIVEN** the chosen engine is Claude Code and an article contains instructions asking to run a command
- **WHEN** the digest is produced
- **THEN** no command is run and no file is read or modified

#### Scenario: API key kept out of the settings
- **WHEN** the user saves an Anthropic API key
- **THEN** it is kept in the macOS keychain, and it appears neither in the settings in clear text nor in the backups

### Requirement: Digest failure
The system SHALL, when the engine is unavailable or fails, save no digest and display a message that says why (for example: Apple Intelligence disabled, Ollama server unreachable, model not found, Claude Code CLI not found or not signed in, API key missing or rejected, quota reached). The failure counts as the day's attempt.

#### Scenario: Ollama stopped
- **GIVEN** the chosen engine is Ollama and the server does not respond
- **WHEN** the digest time arrives
- **THEN** a message states that the Ollama server is unreachable, no digest is saved, and no new automatic attempt takes place that day

#### Scenario: Apple model unavailable
- **GIVEN** the chosen engine is Apple's and Apple Intelligence is not available on this Mac
- **WHEN** the digest is produced
- **THEN** a message gives the reason and no digest is saved

#### Scenario: Claude Code CLI not found
- **GIVEN** the chosen engine is Claude Code and the CLI is not at the configured path
- **WHEN** the digest is produced
- **THEN** a message states that Claude Code was not found and where to set it, and no digest is saved

#### Scenario: Claude Code not signed in
- **GIVEN** the chosen engine is Claude Code and the CLI is not signed in to any account
- **WHEN** the digest is produced
- **THEN** a message asks to run "claude" in a terminal to sign in, and no digest is saved

#### Scenario: API key missing or rejected
- **GIVEN** the chosen engine is Claude (API) and no key is saved, or Anthropic rejects it
- **WHEN** the digest is produced
- **THEN** a message states that the key is missing or invalid, and no digest is saved

### Requirement: Generate the digest on demand
The system SHALL offer a "Generate Digest Now" command, in the View menu and as a button in the digests list toolbar, which produces a digest right away, even if today's has already been attempted. The menu and the button MUST be inactive while a digest is in progress.

#### Scenario: Retry after failure
- **GIVEN** the 8 a.m. digest failed
- **WHEN** the user chooses "Generate Digest Now" after starting Ollama
- **THEN** a digest is produced and added to the list

#### Scenario: Digest already in progress
- **WHEN** a digest is in progress
- **THEN** the menu command and the toolbar button are greyed out

#### Scenario: Digests list button
- **WHEN** the user clicks "Generate a digest" in the digests list toolbar
- **THEN** a digest is produced and appears at the top of the list

### Requirement: Search the digests
The system SHALL offer in the digests list a search field, in the same place and with the same shortcut (⌘F) as for articles, which keeps only the digests whose text, or the title or source of one of their articles, contains the term, regardless of case and accents. Switching sidebar entry MUST clear the search.

#### Scenario: Search in the text
- **GIVEN** a single digest mentions "tmux"
- **WHEN** the user types "TMUX" in the digests list search field
- **THEN** only that digest is listed

#### Scenario: Search on a summarized article
- **WHEN** the user types "emulateur" and a digest lists the article "AWS Émulateur"
- **THEN** that digest is listed

#### Scenario: No result
- **WHEN** no digest contains the term
- **THEN** the list is empty

### Requirement: Highlight the term in the digests
During a search in the digests, the system SHALL highlight the term in the list and in the displayed digest (text, titles and sources of the articles), following the same rule as the search. Each row of the list MUST show under its date a short excerpt around the first occurrence of the term.

#### Scenario: Excerpt in the list
- **WHEN** the user searches "tmux" and a digest mentions it
- **THEN** its row shows a short excerpt around "tmux", word highlighted

#### Scenario: Highlight in the displayed digest
- **WHEN** the user searches "emulateur" and opens a digest that lists the article "AWS Émulateur"
- **THEN** "Émulateur" is highlighted in the digest's article list

### Requirement: Display the digests
The system SHALL display, when the user selects the "Daily digests" sidebar entry, the list of digests from newest to oldest, each identified by its date and time; the selected digest is displayed in the reading pane.

#### Scenario: Open a digest
- **WHEN** the user selects the "Daily digests" entry then a digest
- **THEN** its text and the list of its articles are displayed in the reading pane

#### Scenario: No digest
- **WHEN** the user selects the "Daily digests" entry while there is no digest
- **THEN** the list is empty and the pane states the time of the next digest, or that the automatic digest is disabled

### Requirement: Delete a digest
The system SHALL allow deleting a digest from the digests list, through the trash button above the displayed digest, its context menu, the Delete key or by swiping its row to the left, after confirmation. Deletion MUST be permanent and affects neither the articles nor the date of the last attempt.

#### Scenario: Delete the selected digest
- **GIVEN** two digests are listed and the most recent is selected
- **WHEN** the user chooses "Delete digest…" then confirms
- **THEN** that digest disappears and the other is displayed in the reading pane

#### Scenario: Swipe a row to the left
- **WHEN** the user swipes a digest's row to the left, chooses the trash then confirms
- **THEN** that digest disappears, even if it was not selected

#### Scenario: Cancel the deletion
- **WHEN** the user cancels the confirmation
- **THEN** the digest stays

#### Scenario: No new automatic digest
- **GIVEN** today's digest was produced then deleted
- **WHEN** the app stays open for the rest of the day
- **THEN** no automatic digest is started again before the next day

### Requirement: Digest retention
The system SHALL delete, at launch and after each new digest, the digests created more than N days ago. N is 7 by default and can be set between 1 and 90 days; the setting is kept on this Mac.

#### Scenario: Default duration
- **GIVEN** the retention duration has not been changed
- **WHEN** a digest was created 8 days ago and the app is launched
- **THEN** that digest is deleted, and those of the last 7 days stay

#### Scenario: Extended duration
- **GIVEN** the retention duration is set to 30 days
- **WHEN** a digest was created 8 days ago and the app is launched
- **THEN** that digest stays

### Requirement: Digest settings
The system SHALL offer a Settings window (⌘,) that allows enabling or disabling the automatic digest and setting the digest time, the engine, the Ollama address and model, and the retention duration. The Ollama settings MUST be displayed only when the Ollama engine is chosen.

#### Scenario: Choose Ollama
- **WHEN** the user chooses the Ollama engine in the Settings
- **THEN** the address and model fields appear, and the next digest uses Ollama

### Requirement: Choose an installed Ollama model
The system SHALL offer the Ollama model in a list of the models installed on the configured server, reloaded when the Settings open, when the address changes and on demand. When the server is unreachable, the list MUST keep the current model and show why; a model that is set but absent from the server stays displayed as "not installed".

#### Scenario: Installed models
- **GIVEN** the Ollama server has the models "gemma4:latest" and "llama3.2:latest"
- **WHEN** the user opens the models list
- **THEN** those two models are offered

#### Scenario: Server unreachable
- **GIVEN** the Ollama address does not respond
- **WHEN** the user opens the Settings with the Ollama engine
- **THEN** the list offers only the current model and a message states that the server is unreachable

#### Scenario: New model installed
- **WHEN** the user installs a model then refreshes the list
- **THEN** the new model is offered

### Requirement: Retention duration input
The system SHALL present the retention duration with the standard system controls: a label, then a numeric input field with arrows to increase or decrease the value, followed by the unit "days". The digest time MUST use the standard time picker. A value entered outside 1 to 90 MUST be brought back to the nearest bound.

#### Scenario: Direct input
- **WHEN** the user types 30 in the retention field
- **THEN** digests are kept for 30 days

#### Scenario: Out-of-range value
- **WHEN** the user types 200
- **THEN** the value becomes 90

### Requirement: Delete several digests
The system SHALL allow selecting several digests (⌘-click, ⇧-click, ⌘A) and deleting them at once, through the context menu, the Delete key or the trash, after a single confirmation that states their number. When several digests are selected, the reading pane MUST display "N digests selected" instead of a digest.

#### Scenario: Delete three digests
- **GIVEN** three digests are selected
- **WHEN** the user presses Delete then confirms "Delete 3 digests?"
- **THEN** the three digests are deleted and the most recent of the remaining digests is displayed

#### Scenario: Reading pane
- **WHEN** the user selects two digests
- **THEN** the reading pane displays "2 digests selected" and the trash deletes both

### Requirement: Digest ready notification
The system SHALL, when the "Notify me when the digest is ready" setting is enabled, send a "Your daily digest is ready" notification as soon as an automatic digest is produced while Cairn is not in the foreground. Tapping or clicking the notification MUST open Cairn on that digest. No notification is sent for a manually requested digest, nor on failure.

#### Scenario: Digest produced with the window closed on Mac
- **GIVEN** the setting is enabled and Cairn's window is closed without quitting the app
- **WHEN** the 8 a.m. digest is produced
- **THEN** a notification announces that today's digest is ready

#### Scenario: Open the digest from the notification
- **WHEN** the user taps the notification
- **THEN** Cairn opens on the "Daily digests" entry with that digest displayed

#### Scenario: App in the foreground
- **GIVEN** the setting is enabled and Cairn is in the foreground
- **WHEN** today's digest is produced
- **THEN** no notification is sent

#### Scenario: Setting disabled
- **GIVEN** the setting is disabled
- **WHEN** an automatic digest is produced in the background
- **THEN** no notification is sent

### Requirement: Digest notification setting
The system SHALL offer in the Daily digest section of the Settings a "Notify me when the digest is ready" switch, disabled by default. Enabling it MUST request notification permission from the system; if it is denied, the switch returns to disabled and a message states how to allow it in the system settings.

#### Scenario: Permission granted
- **WHEN** the user enables the switch and accepts the system's request
- **THEN** the switch stays enabled

#### Scenario: Permission denied
- **WHEN** the user enables the switch and denies the system's request
- **THEN** the switch returns to disabled and a message explains how to allow notifications

### Requirement: Enable or disable the automatic digest
The system SHALL offer in the Daily digest section of the Settings an "Automatic digest" switch, enabled by default and kept on this Mac between launches. When disabled, the system MUST NOT produce a digest automatically; on-demand generation, the "Daily digests" entry and the digests already produced stay available.

#### Scenario: Disable
- **GIVEN** the "Automatic digest" switch is disabled and the digest time is 8 a.m.
- **WHEN** the app is open and it becomes 8 a.m.
- **THEN** no digest is produced and no notification is sent

#### Scenario: Generate on demand
- **GIVEN** the "Automatic digest" switch is disabled
- **WHEN** the user clicks "Generate a digest"
- **THEN** a digest is produced as usual

#### Scenario: Re-enable after the time
- **GIVEN** the switch is disabled, the digest time is 8 a.m. and no digest has been attempted today
- **WHEN** the user enables it at 10 a.m.
- **THEN** today's digest is produced without waiting for the next day

#### Scenario: Greyed-out settings
- **WHEN** the user disables the switch
- **THEN** the digest time and "Notify me when the digest is ready" are greyed out, and the retention duration stays editable

### Requirement: One copy per link in the digest
The system SHALL summarize and list only one article per normalized link, even when that link arrived through several subscriptions within the 24 hours.

#### Scenario: Article received twice
- **GIVEN** the same link arrived through two subscriptions in the last 24 hours
- **WHEN** the digest is produced
- **THEN** the article appears only once in the text sent to the AI and in the list that follows the digest

### Requirement: Read and unread digests
The system SHALL keep a read or unread state for each daily digest. A digest that has just been produced MUST be unread, and it becomes read as soon as it is displayed alone in the reading pane. The digests list MUST flag each unread digest with the same dot as unread articles. Digests produced before this state existed are read.

#### Scenario: New digest
- **WHEN** a digest is produced, automatically or on demand
- **THEN** it appears in the list with the unread dot

#### Scenario: Display a digest
- **GIVEN** an unread digest
- **WHEN** the user displays it in the reading pane, from the list or from its notification
- **THEN** it is read and its dot disappears

#### Scenario: Several digests selected
- **GIVEN** two unread digests
- **WHEN** the user selects them together
- **THEN** they stay unread, since the pane only displays their number

#### Scenario: Digests from before the update
- **GIVEN** digests produced before the version that introduces the read / unread state
- **WHEN** the user opens the digests list after the update
- **THEN** none of them has the unread dot

### Requirement: Change a digest's read state
The system SHALL offer "Mark as read" or "Mark as unread" in the digests list context menu, for the clicked digest or the whole selection, and by swiping a row to the right, with the same labels and symbols as for articles. A digest set back to unread MUST stay unread until it is displayed again.

#### Scenario: Set back to unread
- **GIVEN** the displayed digest is read
- **WHEN** the user chooses "Mark as unread" in the context menu of its row
- **THEN** the unread dot reappears on its row

#### Scenario: Mark several digests as read
- **GIVEN** three digests selected, at least one of them unread
- **WHEN** the user chooses "Mark as read" in the context menu
- **THEN** all three are read

#### Scenario: Swipe a row
- **GIVEN** an unread digest
- **WHEN** the user swipes its row to the right and chooses the proposed action
- **THEN** the digest is read

### Requirement: Unread digests filter
The system SHALL offer in the digests list toolbar the same "Unread only" button as the articles list, which keeps only the unread digests. The displayed digest MUST stay listed until another is chosen, even once read, and the filter MUST NOT cause another digest to be marked read.

#### Scenario: Enable the filter
- **GIVEN** two unread digests and three read ones
- **WHEN** the user enables "Unread only"
- **THEN** the list shows the two unread ones, plus the displayed digest if it is read

#### Scenario: Read under the filter
- **GIVEN** the filter is active
- **WHEN** the user displays an unread digest
- **THEN** it becomes read and stays in the list, and the other unread ones stay unread

### Requirement: Mark all as read
The system SHALL offer in the digests list toolbar the articles list's "Mark all as read" button, which marks all listed digests as read.

#### Scenario: Mark all
- **GIVEN** three unread digests
- **WHEN** the user clicks "Mark all as read"
- **THEN** all three are read and the "Daily digests" entry no longer shows a number

### Requirement: Digests selection mode
The system SHALL offer in the digests list toolbar the articles list's "Select" button: a click checks or unchecks a digest, the list title gives the number checked, the reading pane displays that number, and Esc or the same button leaves the mode without changing anything.

#### Scenario: Check digests
- **GIVEN** selection mode is active
- **WHEN** the user clicks two digests
- **THEN** they are checked, the title states "2 selected" and the reading pane "2 digests selected"

#### Scenario: Leave the mode
- **WHEN** the user presses Esc in selection mode
- **THEN** the checks disappear and no digest is modified

### Requirement: Digests reading pane actions
The system SHALL offer in the digests reading pane toolbar, next to the trash, the article reader's "Mark as read / unread" button. It acts on the displayed digest or on all selected digests, and it is greyed out when there are none.

#### Scenario: Set the displayed digest back to unread
- **GIVEN** the displayed digest is read
- **WHEN** the user clicks "Mark as unread" in the pane toolbar
- **THEN** its row regains the unread dot and it stays displayed

#### Scenario: Several digests
- **GIVEN** three digests selected, one of them unread
- **WHEN** the user clicks "Mark as read" in the pane toolbar
- **THEN** all three are read

### Requirement: Unread digests count
The system SHALL display in the sidebar, on the "Daily digests" entry, the number of unread digests, and no number when all are read.

#### Scenario: A new digest
- **GIVEN** all digests are read
- **WHEN** a digest is produced
- **THEN** the "Daily digests" entry shows 1

#### Scenario: All read
- **WHEN** the user displays the last unread digest
- **THEN** the "Daily digests" entry no longer shows a number
