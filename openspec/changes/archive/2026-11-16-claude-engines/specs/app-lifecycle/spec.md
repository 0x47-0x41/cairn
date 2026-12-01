# Spec Delta

## ADDED Requirements

### Requirement: Import data from the old sandboxed version
The system SHALL, at the first launch of a non-sandboxed version, carry over the articles, subscriptions, cairns, summaries, settings and backup folder of the sandboxed version, if it does not yet have data of its own. The data of the old container MUST NOT be deleted or modified.

#### Scenario: Update from a sandboxed version
- **GIVEN** the user has articles, cairns and settings in a sandboxed version of Cairn
- **WHEN** they launch a non-sandboxed version for the first time
- **THEN** they find their articles, cairns, summaries, settings and backup folder

#### Scenario: Old container intact
- **WHEN** the data has been carried over
- **THEN** the old container is still present and unchanged

#### Scenario: No second carry-over
- **GIVEN** the non-sandboxed version already has its own data
- **WHEN** the user relaunches Cairn
- **THEN** nothing is copied from the old container

#### Scenario: Fresh install
- **GIVEN** no old container exists
- **WHEN** the user launches Cairn for the first time
- **THEN** Cairn starts with an empty database, without error
