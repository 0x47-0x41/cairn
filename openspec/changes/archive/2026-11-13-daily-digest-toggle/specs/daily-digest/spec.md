# Spec Delta

## ADDED Requirements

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

## MODIFIED Requirements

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

### Requirement: Display the digests
The system SHALL display, when the user selects the "Daily digests" sidebar entry, the list of digests from newest to oldest, each identified by its date and time; the selected digest is displayed in the reading pane.

#### Scenario: Open a digest
- **WHEN** the user selects the "Daily digests" entry then a digest
- **THEN** its text and the list of its articles are displayed in the reading pane

#### Scenario: No digest
- **WHEN** the user selects the "Daily digests" entry while there is no digest
- **THEN** the list is empty and the pane states the time of the next digest, or that the automatic digest is disabled

### Requirement: Digest settings
The system SHALL offer a Settings window (⌘,) that allows enabling or disabling the automatic digest and setting the digest time, the engine, the Ollama address and model, and the retention duration. The Ollama settings MUST be displayed only when the Ollama engine is chosen.

#### Scenario: Choose Ollama
- **WHEN** the user chooses the Ollama engine in the Settings
- **THEN** the address and model fields appear, and the next digest uses Ollama
