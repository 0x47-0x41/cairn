# Spec Delta

## ADDED Requirements

### Requirement: Automatic full article for excerpts
The system SHALL, after each refresh, fetch the full text of recent web articles whose feed content is only an excerpt, in any subscription, without user action. An article MUST be attempted once; a failure keeps the feed content.

#### Scenario: Feed that only gives an excerpt
- **GIVEN** a subscription not set to "Always load full articles"
- **AND** a new article whose feed content is under 500 characters of text
- **WHEN** a refresh completes
- **THEN** the article's full text is displayed from its first view, without user action

#### Scenario: Feed that gives the whole article
- **WHEN** a refresh brings a new article whose feed content is 500 characters of text or more
- **THEN** its page is not downloaded and the feed content is displayed

#### Scenario: Old article
- **WHEN** an article was published more than 7 days ago and its feed content is an excerpt
- **THEN** its full text is not loaded automatically, and stays available through the "Full article" action

#### Scenario: Video or podcast
- **WHEN** an article is a YouTube video, has an audio file, or has no http or https link
- **THEN** its full text is not loaded automatically

#### Scenario: Failure
- **GIVEN** the full text of an excerpt article could not be loaded
- **WHEN** a later refresh completes
- **THEN** the article is not attempted again automatically, and the feed content stays displayed

#### Scenario: Subscription set to always load
- **GIVEN** a subscription is set to "Always load full articles"
- **WHEN** a refresh completes
- **THEN** the articles published since the option was turned on are loaded whatever the length of their feed content
