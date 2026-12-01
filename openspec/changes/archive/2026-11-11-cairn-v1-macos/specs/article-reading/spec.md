# Spec Delta

## Purpose

Lets the user quickly skim received articles, read them with the content provided by the feed or in the browser, and lets whatever has not been kept fade away.

## ADDED Requirements

### Requirement: List articles
The system SHALL display the articles of the selected subscription, or of all subscriptions through an "All articles" view, from newest to oldest. Each article MUST show its title, its source, its date and whether it is read or not.

#### Scenario: All articles view
- **WHEN** the user selects "All articles"
- **THEN** the articles of all subscriptions are listed from newest to oldest

#### Scenario: Single subscription view
- **WHEN** the user selects a subscription
- **THEN** only the articles of that subscription are listed

### Requirement: Filter unread
The system SHALL allow displaying only unread articles in the current list.

#### Scenario: Filter enabled
- **WHEN** the user enables the "Unread" filter
- **THEN** only the unread articles of the current list are displayed

### Requirement: Display an article
The system SHALL display the title, source, date and feed-provided content of the selected article, formatted (rendered HTML). The content MUST be displayed without running any script or loading any remote content other than images.

#### Scenario: Selecting an article
- **WHEN** the user selects an article
- **THEN** its content is displayed in the reading pane

#### Scenario: Article without content
- **WHEN** the selected article has neither content nor summary in the feed
- **THEN** the pane indicates that no content is available and offers to open it in the browser

### Requirement: Read / unread state
The system SHALL mark an article as read when it is displayed, and MUST allow setting it back to unread manually or marking all articles of the current list as read.

#### Scenario: Reading an article
- **WHEN** the user displays an unread article
- **THEN** the article is marked read and the unread counter of its subscription decreases

#### Scenario: Mark all as read
- **WHEN** the user chooses "Mark all as read" on the current list
- **THEN** all articles in that list become read

### Requirement: Open in the browser
The system SHALL allow opening the article's link in the default browser.

#### Scenario: Opening
- **WHEN** the user asks to open the article in the browser
- **THEN** the default browser opens on the article's link

### Requirement: Purge unkept articles
The system SHALL automatically delete unkept articles whose publication date is more than 30 days old. Kept articles MUST NOT be purged.

#### Scenario: Old unkept article
- **WHEN** the application starts and an unkept article is more than 30 days old
- **THEN** that article is deleted

#### Scenario: Old kept article
- **WHEN** the application starts and a kept article is more than 30 days old
- **THEN** that article is preserved
