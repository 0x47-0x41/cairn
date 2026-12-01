# Spec Delta

## Purpose

Fetches new articles from subscribed feeds, at launch and on demand, without creating duplicates and without a failing feed blocking the others.

## ADDED Requirements

### Requirement: Refresh at launch
The system SHALL fetch all subscribed feeds when the application launches, without blocking the interface.

#### Scenario: Application launch
- **WHEN** the user launches the application
- **THEN** the feeds are fetched and new articles appear while the interface stays usable

### Requirement: Refresh on demand
The system SHALL allow refreshing all feeds through a command and the ⌘R shortcut. An indicator MUST signal that a refresh is in progress, and a new request during an ongoing refresh MUST be ignored.

#### Scenario: Manual refresh
- **WHEN** the user presses ⌘R
- **THEN** all feeds are fetched and an indicator is visible until the end

#### Scenario: Double request
- **WHEN** the user presses ⌘R while a refresh is in progress
- **THEN** no second refresh is started

### Requirement: Extract articles
The system SHALL extract from each RSS, Atom or JSON Feed the articles with their title, link, publication date and content (or summary). An article without a date MUST receive the date of its first fetch.

#### Scenario: Article without a date
- **WHEN** a feed contains an article without a publication date
- **THEN** the article is saved with the date at which it was fetched

### Requirement: Deduplicate articles
The system MUST NOT create the same article of a given subscription twice. An article is identified by its feed identifier (guid/id), or failing that by its link. The read state, kept state, note and tags of an already known article MUST be preserved.

#### Scenario: Successive refreshes
- **WHEN** a feed is fetched twice with no new article
- **THEN** the number of articles of that subscription is unchanged and their states are preserved

### Requirement: Isolate errors per feed
The system SHALL keep fetching the other feeds when one of them fails (network, invalid format), and MUST report the error on the subscription concerned.

#### Scenario: One feed in error
- **WHEN** a feed is unreachable during a refresh
- **THEN** the other feeds are updated and the subscription in error shows an error indicator

### Requirement: Ignore already expired articles
The system MUST NOT re-import an article whose publication date exceeds the retention period of unkept articles.

#### Scenario: Old article still present in the feed
- **WHEN** a feed contains an article published more than 30 days ago and absent from the database
- **THEN** that article is not added
