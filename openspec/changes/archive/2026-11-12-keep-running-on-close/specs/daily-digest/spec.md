# Spec Delta

## MODIFIED Requirements

### Requirement: Daily digest time
The system SHALL produce one digest per day at the time set by the user, 8 am by default. The setting MUST be kept on this Mac between launches. The digest is produced as long as the app is running, even with no window open; no process runs when it is quit.

#### Scenario: Time reached with the app open
- **GIVEN** the digest time is 8 am and no digest has been attempted yet today
- **WHEN** the app is open and it becomes 8 am
- **THEN** a digest is produced within the minute

#### Scenario: Time reached with no window
- **GIVEN** the digest time is 8 am, no digest has been attempted yet today, and the window has been closed without quitting the app
- **WHEN** it becomes 8 am
- **THEN** a digest is produced within the minute and appears when the window is reopened

#### Scenario: Time change
- **GIVEN** today's digest has not been attempted yet
- **WHEN** the user sets the time to a moment already past today
- **THEN** today's digest is produced without waiting for the next day

#### Scenario: A single automatic attempt per day
- **GIVEN** today's digest has already been attempted, successfully or not
- **WHEN** the app stays open for the rest of the day
- **THEN** no other automatic digest is launched before the next day
