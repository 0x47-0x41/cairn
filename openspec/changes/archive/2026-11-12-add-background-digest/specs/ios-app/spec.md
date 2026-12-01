# Spec Delta

## ADDED Requirements

### Requirement: Background refresh on iOS
The system SHALL ask iOS to refresh subscriptions in the background, at most once an hour, so that the list is up to date on opening. The exact moment and frequency MUST remain decided by iOS; the app promises no time.

#### Scenario: List up to date on opening
- **GIVEN** Cairn has been in the background for several hours and iOS has granted a refresh
- **WHEN** the user returns to the app
- **THEN** the articles published in the meantime are already listed

#### Scenario: Background refresh disabled
- **GIVEN** the user has disabled background refresh for Cairn in the iOS settings
- **WHEN** the app returns to the foreground
- **THEN** the subscriptions are refreshed as today, on return to the app

### Requirement: Daily digest in the background on iOS
The system SHALL ask iOS to run the daily digest in the background from the set time. When iOS gives it the opportunity and no digest has been attempted that day, the system refreshes the subscriptions then produces the digest. If the AI engine cannot work in the background, the attempt MUST NOT count for the day: the digest is produced on return to the app.

#### Scenario: Digest ready on waking up
- **GIVEN** the digest time is 8 a.m., the app is in the background and iOS grants it time after 8 a.m.
- **WHEN** the user opens Cairn at 9 a.m.
- **THEN** the daily digest is already there, with no wait

#### Scenario: Engine unavailable in the background
- **GIVEN** the chosen engine cannot work in the background
- **WHEN** iOS grants the app time after the digest time
- **THEN** no digest is recorded as attempted and the digest is produced on return to the app

#### Scenario: iOS grants no time
- **GIVEN** iOS has given the app no opportunity since the digest time
- **WHEN** the user returns to the app
- **THEN** the daily digest is produced at that moment, as today

## REMOVED Requirements

### Requirement: Daily digest in the foreground
**Reason**: The digest and the refresh can now happen in the background when iOS allows it.
**Migration**: Replaced by "Daily digest in the background on iOS"; the catch-up on return to the app remains handled by "Catch-up at launch" of `daily-digest`.
