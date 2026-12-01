# app-lifecycle Specification

## Purpose

Defines how Cairn starts, stays active and ends: closing the window does not quit the application, which keeps running until the user explicitly quits it.

## Requirements

### Requirement: Close the window without quitting
The system SHALL keep running when the user closes the main window. The application MUST remain present in the Dock.

#### Scenario: Window closed
- **WHEN** the user closes the main window (⌘W or close button)
- **THEN** the window disappears and the application stays active in the Dock

### Requirement: Reopen the window
The system SHALL reopen the main window when the user clicks the Dock icon or relaunches the application while no window is open.

#### Scenario: Click on the Dock icon
- **GIVEN** the application is running with no window open
- **WHEN** the user clicks the Cairn icon in the Dock
- **THEN** the main window is displayed

### Requirement: Quit the application
The system SHALL terminate when the user chooses Quit (⌘Q), saving any pending changes.

#### Scenario: Quit with ⌘Q
- **WHEN** the user presses ⌘Q, with the window open or not
- **THEN** the application terminates and the last change is kept at the next launch

### Requirement: Single startup
The system SHALL run the startup work (cairn preparation, purge, refresh, scheduling of the daily digest) only once per launch. Reopening the window MUST NOT run it again.

#### Scenario: Window reopened
- **GIVEN** the application has started then the window was closed
- **WHEN** the user reopens the window
- **THEN** no purge or automatic refresh is run, and at most one automatic digest is produced that day

### Requirement: Import data from the old sandboxed version
The system SHALL, on the first launch of a non-sandboxed version, import the articles, subscriptions, cairns, summaries, settings and backup folder of the sandboxed version, if it has no data of its own yet. The old container's data MUST NOT be deleted or modified.

#### Scenario: Update from a sandboxed version
- **GIVEN** the user has articles, cairns and settings in a sandboxed version of Cairn
- **WHEN** they launch a non-sandboxed version for the first time
- **THEN** they find their articles, cairns, summaries, settings and backup folder

#### Scenario: Old container intact
- **WHEN** the data has been imported
- **THEN** the old container is still present and unchanged

#### Scenario: No duplicate import
- **GIVEN** the non-sandboxed version already has its own data
- **WHEN** the user relaunches Cairn
- **THEN** nothing is copied from the old container

#### Scenario: Fresh installation
- **GIVEN** no old container exists
- **WHEN** the user launches Cairn for the first time
- **THEN** Cairn starts with an empty database, without error
