# app-updates Specification

## Purpose

Keep Cairn up to date without manual reinstallation, thanks to Sparkle and GitHub releases.

## Requirements

### Requirement: Check for updates
The system SHALL automatically check, once a day, whether a newer version of Cairn is published, and MUST offer "Check for Updates…" in the Cairn menu to check right away. A newer version SHALL be offered for installation, then Cairn restarts on that version. Cairn Dev MUST NOT check for updates.

#### Scenario: New version published
- **GIVEN** version 2.3.0 is installed and 2.4.0 is published
- **WHEN** the user chooses "Check for Updates…"
- **THEN** Cairn offers to install 2.4.0

#### Scenario: Already up to date
- **WHEN** the user checks for updates while the latest version is installed
- **THEN** Cairn indicates that it is up to date

### Requirement: Signed updates
The system MUST only install an update whose EdDSA signature matches the public key embedded in the app. Each release SHALL publish, with its signed DMG, an appcast describing that version.

#### Scenario: Tampered archive
- **WHEN** the downloaded DMG does not match its signature
- **THEN** the update is refused and the installed app stays unchanged
