# Spec Delta

## MODIFIED Requirements

### Requirement: Digest content
The system SHALL, to produce a digest, first refresh the subscriptions then summarize the articles published in the 24 hours preceding the time of the digest, across all subscriptions. The digest MUST be written in the interface language (French or English), group related topics, and be followed by the list of the summarized articles with their title, their source and a link to each.

#### Scenario: Articles of the day
- **GIVEN** five articles were published in the last 24 hours and others before
- **WHEN** the digest is produced
- **THEN** it covers only those five articles, and all five appear in the list that follows it

#### Scenario: Link to an article
- **WHEN** the user clicks an article in a digest's list
- **THEN** the article opens in the browser

#### Scenario: No articles
- **WHEN** no article was published in the last 24 hours at the time of the digest
- **THEN** no digest is created and the AI is not called

#### Scenario: Digest in the interface language
- **GIVEN** the interface is in English
- **WHEN** today's digest is produced
- **THEN** the engine is instructed to write the digest in English
