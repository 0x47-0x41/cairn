## ADDED Requirements

### Requirement: Refresh automatically
The system SHALL refresh all subscribed feeds at regular intervals as long as the application runs, with the window open or closed. The interval MUST be counted from the end of the last refresh, whether it was due to launch, a request or the automatic refresh. An automatic refresh MUST NOT be started while another refresh is in progress.

#### Scenario: Interval elapsed
- **GIVEN** the frequency is set to 30 minutes
- **WHEN** 30 minutes have elapsed since the end of the last refresh
- **THEN** the feeds are fetched and the new articles appear

#### Scenario: Window closed
- **GIVEN** the application runs with no window open
- **WHEN** the interval has elapsed
- **THEN** the feeds are fetched

#### Scenario: On-demand refresh in the meantime
- **GIVEN** the frequency is set to 30 minutes
- **WHEN** the user presses ⌘R 20 minutes after the last refresh
- **THEN** the next automatic refresh takes place 30 minutes after the end of that one

#### Scenario: Refresh in progress
- **WHEN** the interval elapses during a refresh
- **THEN** no second refresh is started

#### Scenario: Waking from sleep
- **WHEN** the Mac wakes from sleep after more than one interval
- **THEN** a refresh takes place within the minute

### Requirement: Automatic refresh frequency
The system SHALL offer in Settings the choice of the automatic refresh frequency: Never, every 15 minutes, 30 minutes, 1 hour or 2 hours. The default value MUST be 30 minutes. "Never" MUST stop the automatic refresh without changing the refresh at launch or on demand.

#### Scenario: Default value
- **WHEN** the user opens Settings for the first time
- **THEN** the frequency shows 30 minutes

#### Scenario: Never
- **GIVEN** the frequency is set to Never
- **WHEN** the application stays open for several hours
- **THEN** no automatic refresh takes place, and ⌘R still refreshes

#### Scenario: Shortened interval
- **GIVEN** the last refresh was 20 minutes ago
- **WHEN** the user changes the frequency from 30 to 15 minutes
- **THEN** a refresh takes place within the minute
