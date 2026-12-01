## MODIFIED Requirements

### Requirement: Purge unkept articles
The system SHALL automatically delete, at launch, unkept articles whose publication date exceeds the configured retention period ("Retain unkept articles": 7, 14 or 30 days, 2, 3 or 6 months, 1 year; 30 days by default). Kept articles MUST NOT be purged.

#### Scenario: Old unkept article
- **GIVEN** the retention period is 30 days
- **WHEN** the application starts and an unkept article is more than 30 days old
- **THEN** that article is deleted

#### Scenario: Old kept article
- **WHEN** the application starts and a kept article exceeds the retention period
- **THEN** that article is kept

#### Scenario: Extended period
- **GIVEN** the retention period is 3 months
- **WHEN** the application starts and an unkept article is 45 days old
- **THEN** that article is kept

## ADDED Requirements

### Requirement: Article order
The system SHALL offer in the View menu "Article Order": "Newest First" (default) or "Oldest First". The choice MUST apply to all article lists and be kept between launches.

#### Scenario: Oldest first
- **WHEN** the user chooses "Oldest First"
- **THEN** the displayed list starts with the oldest article

#### Scenario: Cairn
- **GIVEN** the order is "Oldest First"
- **WHEN** the user displays a cairn
- **THEN** its articles start with the first one kept
