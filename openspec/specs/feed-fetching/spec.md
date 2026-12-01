# feed-fetching Specification

## Purpose

Fetches the new articles of the subscribed feeds, at launch and on demand, without creating duplicates and without a failing feed blocking the others.

## Requirements

### Requirement: Refresh at launch
The system SHALL fetch all subscribed feeds when the application launches, without blocking the interface.

#### Scenario: Application launch
- **WHEN** the user launches the application
- **THEN** the feeds are fetched and the new articles appear while the interface remains usable

### Requirement: Refresh on demand
The system SHALL let the user refresh all feeds through a command and the shortcut ⌘R. An indicator MUST show that a refresh is in progress, and a new request during a refresh in progress MUST be ignored.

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
- **THEN** the article is saved with the date on which it was fetched

### Requirement: Deduplicate articles
The system MUST NOT create the same article twice for the same subscription. An article is identified by its feed identifier (guid/id), or failing that by its link. The read state, kept state, note and tags of an already known article MUST be preserved.

#### Scenario: Successive refreshes
- **WHEN** a feed is fetched twice with no new article
- **THEN** the number of articles of that subscription is unchanged and their states are preserved

### Requirement: Isolate errors per feed
The system SHALL keep fetching the other feeds when one of them fails (network, invalid format), and MUST report the error on the subscription concerned.

#### Scenario: One feed in error
- **WHEN** a feed is unreachable during a refresh
- **THEN** the other feeds are updated and the subscription in error shows an error indicator

### Requirement: Ignore already expired articles
The system MUST NOT re-import an article whose publication date exceeds the configured retention period for unkept articles.

#### Scenario: Old article still in the feed
- **GIVEN** the retention period is 30 days
- **WHEN** a feed contains an article published more than 30 days ago and absent from the database
- **THEN** that article is not added

### Requirement: Refresh automatically
The system SHALL refresh all subscribed feeds at a regular interval as long as the application is running, with the window open or closed. The interval MUST be counted from the end of the last refresh, whether it was due to launch, to a request or to the automatic refresh. An automatic refresh MUST NOT be started while another refresh is in progress.

#### Scenario: Interval elapsed
- **GIVEN** the frequency is set to 30 minutes
- **WHEN** 30 minutes have elapsed since the end of the last refresh
- **THEN** the feeds are fetched and the new articles appear

#### Scenario: Window closed
- **GIVEN** the application is running with no open window
- **WHEN** the interval has elapsed
- **THEN** the feeds are fetched

#### Scenario: On-demand refresh in the meantime
- **GIVEN** the frequency is set to 30 minutes
- **WHEN** the user presses ⌘R 20 minutes after the last refresh
- **THEN** the next automatic refresh takes place 30 minutes after the end of that one

#### Scenario: Refresh in progress
- **WHEN** the interval elapses during a refresh
- **THEN** no second refresh is started

#### Scenario: Back from sleep
- **WHEN** the Mac wakes from sleep after more than one interval
- **THEN** a refresh takes place within a minute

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
- **THEN** a refresh takes place within a minute

### Requirement: Notify of new articles of a subscription
The system SHALL let the user enable, from the context menu of one or more subscriptions, "Notify of new articles" (off by default). After a refresh, each subscription so configured that received new articles MUST post a notification carrying its name and the article title, or their number if there are several. A click on the notification SHALL show that subscription. Adding a subscription MUST NOT notify.

#### Scenario: One new article
- **GIVEN** the subscription "Blog" is set to notify
- **WHEN** a refresh adds the article "Release 2.0" to it
- **THEN** a notification "Blog" announces "Release 2.0"

#### Scenario: Subscription not set
- **WHEN** a refresh adds articles to a subscription not set to notify
- **THEN** no notification is posted

#### Scenario: Click on the notification
- **WHEN** the user clicks the notification of "Blog"
- **THEN** Cairn comes to the foreground and shows the subscription "Blog"

### Requirement: Duplicates across subscriptions
The system SHALL create as read a new article whose link, once normalized, is already that of an existing article from another subscription. Normalization MUST ignore the http/https scheme, the case of the host, a `www.` prefix, the fragment, the trailing slash and `utm_*` parameters. An article without a link MUST NOT be considered a duplicate.

#### Scenario: Same article through two subscriptions
- **GIVEN** the subscription "Blog" contains an unread article with the link `https://exemple.fr/post`
- **WHEN** the subscription "Aggregator" receives an article with the link `http://www.exemple.fr/post/?utm_source=rss`
- **THEN** that article is saved in "Aggregator", already read, and the unread count of "All articles" does not change

#### Scenario: Duplicates in the same refresh
- **WHEN** two subscriptions bring the same unknown link during the same refresh
- **THEN** the first saved article is unread and the second is read

#### Scenario: Article without a link
- **WHEN** two subscriptions each bring an article without a link
- **THEN** both are saved unread
