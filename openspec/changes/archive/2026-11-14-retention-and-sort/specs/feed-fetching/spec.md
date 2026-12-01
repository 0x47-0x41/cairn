## MODIFIED Requirements

### Requirement: Ignore already expired articles
The system MUST NOT re-import an article whose publication date exceeds the configured retention period of unkept articles.

#### Scenario: Old article still in the feed
- **GIVEN** the retention period is 30 days
- **WHEN** a feed contains an article published more than 30 days ago and absent from the database
- **THEN** that article is not added
