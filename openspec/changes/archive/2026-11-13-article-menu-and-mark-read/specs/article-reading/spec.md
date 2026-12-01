# Spec Delta

## ADDED Requirements

### Requirement: Mark a subscription or a folder as read
The system SHALL offer "Mark all as read" in the context menu of one or several subscriptions and in that of a folder in the sidebar. The action MUST mark as read all the articles of those subscriptions, or of all the subscriptions in the folder, without changing the displayed entry. It MUST be grayed out when they have no unread article.

#### Scenario: Subscription with unread articles
- **GIVEN** a subscription has three unread articles
- **WHEN** the user chooses "Mark all as read" in its context menu
- **THEN** its three articles are read and its unread counter disappears, as does their share in the other counters

#### Scenario: Folder
- **GIVEN** a folder contains two subscriptions each having unread articles
- **WHEN** the user chooses "Mark all as read" in the folder's context menu
- **THEN** all the articles of both subscriptions are read

#### Scenario: Nothing to mark
- **WHEN** the user opens the context menu of a subscription without unread articles
- **THEN** "Mark all as read" is grayed out

### Requirement: Article menu
The system SHALL offer in the menu bar an "Article" menu with the same actions, in the same order, as an article's context menu. They MUST apply to the displayed article or the selected articles, and be grayed out without a displayed article list. Keep MUST have the shortcut ⇧⌘L, Mark as read or unread ⇧⌘U, and Open in browser ⌘↩.

#### Scenario: Toggling by keyboard
- **GIVEN** a read article is displayed
- **WHEN** the user presses ⇧⌘U, then ⇧⌘U again
- **THEN** the article becomes unread again, then read again

#### Scenario: Multiple selection
- **GIVEN** three unread articles are selected
- **WHEN** the user chooses Article > Mark as read
- **THEN** the three articles are read

#### Scenario: No article list
- **WHEN** "Daily digests" is displayed
- **THEN** the actions of the "Article" menu are grayed out
