# Spec Delta

## Purpose

Lets the user choose the sources of their news watch: subscribe to RSS/Atom feeds, manage them, and exchange them with other readers via OPML.

## ADDED Requirements

### Requirement: Add a subscription by URL
The system SHALL allow adding a subscription from the URL of an RSS or Atom feed. The system MUST verify that the URL returns a readable feed before saving the subscription, and use the feed's title as the subscription's name.

#### Scenario: Valid feed
- **WHEN** the user enters the URL of a valid RSS or Atom feed
- **THEN** the subscription is saved with the feed's title and its articles appear

#### Scenario: Invalid or unreachable URL
- **WHEN** the user enters a URL that does not return a readable feed
- **THEN** no subscription is created and an error message explains the problem

#### Scenario: Feed already followed
- **WHEN** the user enters the URL of a feed they are already subscribed to
- **THEN** no duplicate is created and the user is informed

### Requirement: List subscriptions
The system SHALL display the list of subscriptions with, for each one, its name and the number of unread articles.

#### Scenario: Displaying the list
- **WHEN** the user opens the application with at least one subscription
- **THEN** each subscription appears with its name and its number of unread articles

### Requirement: Delete a subscription
The system SHALL allow deleting a subscription. Its unkept articles MUST be deleted; its articles kept in the cairn MUST be preserved.

#### Scenario: Deletion with kept articles
- **WHEN** the user deletes a subscription one of whose articles is kept
- **THEN** the subscription and its unkept articles disappear, the kept article stays in the cairn

### Requirement: Import an OPML file
The system SHALL allow importing an OPML file and creating a subscription for each feed it contains, including feeds nested in folders. Folders MUST be ignored (flat import) and already followed feeds MUST be skipped.

#### Scenario: Importing an OPML with folders
- **WHEN** the user imports an OPML containing feeds spread across folders
- **THEN** a subscription is created for each feed, without any folder structure

#### Scenario: Reimporting the same file
- **WHEN** the user imports an OPML whose feeds are all already followed
- **THEN** no subscription is added and the user sees the number of skipped feeds

#### Scenario: Unreadable OPML file
- **WHEN** the user imports a file that is not a valid OPML
- **THEN** no subscription is created and an error message is displayed

### Requirement: Export subscriptions as OPML
The system SHALL allow exporting all subscriptions to an OPML 2.0 file that the user saves wherever they wish. Each feed MUST appear in it with its name and URL.

#### Scenario: Export then reimport
- **WHEN** the user exports their subscriptions then reimports the file into an empty database
- **THEN** the same subscriptions are recreated
