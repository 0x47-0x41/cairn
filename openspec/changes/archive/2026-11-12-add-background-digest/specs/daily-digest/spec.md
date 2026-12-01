# Spec Delta

## ADDED Requirements

### Requirement: Digest ready notification
The system SHALL, when the "Notify me when the digest is ready" setting is on, send a "Your daily digest is ready" notification as soon as an automatic digest is produced while Cairn is not in the foreground. Tapping or clicking the notification MUST open Cairn on that digest. No notification is sent for a digest requested manually, nor on failure.

#### Scenario: Digest produced with the window closed on Mac
- **GIVEN** the setting is on and the Cairn window is closed without quitting the app
- **WHEN** the 8 a.m. digest is produced
- **THEN** a notification announces that the daily digest is ready

#### Scenario: Opening the digest from the notification
- **WHEN** the user taps the notification
- **THEN** Cairn opens on the "Daily digests" entry with that digest displayed

#### Scenario: App in the foreground
- **GIVEN** the setting is on and Cairn is in the foreground
- **WHEN** the daily digest is produced
- **THEN** no notification is sent

#### Scenario: Setting off
- **GIVEN** the setting is off
- **WHEN** an automatic digest is produced in the background
- **THEN** no notification is sent

### Requirement: Digest notification setting
The system SHALL offer in the Daily digest section of Settings a "Notify me when the digest is ready" switch, off by default. Turning it on MUST request notification permission from the system; if it is refused, the switch returns to off and a message explains how to allow it in the system settings.

#### Scenario: Permission granted
- **WHEN** the user turns the switch on and accepts the system request
- **THEN** the switch stays on

#### Scenario: Permission refused
- **WHEN** the user turns the switch on and refuses the system request
- **THEN** the switch returns to off and a message explains how to allow notifications
