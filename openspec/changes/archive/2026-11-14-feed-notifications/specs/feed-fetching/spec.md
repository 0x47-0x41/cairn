## ADDED Requirements

### Requirement: Notify of a subscription's new articles
The system SHALL allow enabling, from the context menu of one or several subscriptions, "Notify of new articles" (off by default). After a refresh, each subscription so set that received new articles MUST post a notification carrying its name and the article's title, or their number if there are several. A click on the notification SHALL display that subscription. Adding a subscription MUST NOT notify.

#### Scenario: One new article
- **GIVEN** the subscription "Blog" is set to notify
- **WHEN** a refresh adds the article "Release 2.0" to it
- **THEN** a "Blog" notification announces "Release 2.0"

#### Scenario: Subscription not set
- **WHEN** a refresh adds articles to a subscription not set to notify
- **THEN** no notification is posted

#### Scenario: Click on the notification
- **WHEN** the user clicks the "Blog" notification
- **THEN** Cairn comes to the foreground and displays the "Blog" subscription
