# Spec Delta

## Purpose

Defines how Cairn starts, stays active and terminates: closing the window does not quit the application, which keeps running until the user explicitly quits it.

## ADDED Requirements

### Requirement: Close the window without quitting
The system SHALL keep running when the user closes the main window. The application MUST remain present in the Dock.

#### Scenario: Window closing
- **WHEN** the user closes the main window (⌘W or close button)
- **THEN** the window disappears and the application stays active in the Dock

### Requirement: Reopen the window
The system SHALL reopen the main window when the user clicks the Dock icon or relaunches the application while no window is open.

#### Scenario: Click on the Dock icon
- **GIVEN** the application is running with no window open
- **WHEN** the user clicks Cairn's icon in the Dock
- **THEN** the main window is displayed

### Requirement: Quit the application
The system SHALL terminate when the user chooses Quit (⌘Q), saving the changes in progress.

#### Scenario: Quit with ⌘Q
- **WHEN** the user presses ⌘Q, window open or not
- **THEN** the application terminates and the last modification is kept at the next launch

### Requirement: Single startup
The system SHALL run the startup work (cairn preparation, purge, refresh, daily digest scheduling) only once per launch. Reopening the window MUST NOT rerun it.

#### Scenario: Window reopening
- **GIVEN** the application has started then the window has been closed
- **WHEN** the user reopens the window
- **THEN** no automatic purge or refresh is launched, and at most one automatic digest is produced that day
