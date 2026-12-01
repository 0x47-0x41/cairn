# sharing Specification

## Purpose
Allows sending an article from Cairn to other apps (Messages, Mail, Notes…) through the system Share button.

## Requirements

### Requirement: Share an article
The system SHALL offer a "Share" action in the reading pane toolbar and in an article's context menu. It opens the system share sheet with the article's title and link. The action MUST be unavailable for an article without an http or https link.

#### Scenario: Send an article through Messages
- **WHEN** the user chooses "Share" on an article, then Messages
- **THEN** a message is prepared with the article's title and link

#### Scenario: Article without a web link
- **WHEN** the article has no http or https link
- **THEN** the "Share" action is unavailable

### Requirement: Copy the link
The system SHALL offer "Copy link" in an article's context menu and in the "Article" menu. The action MUST place the article's web link on the clipboard; for several articles, it is titled "Copy links" and places one link per line. It MUST be greyed out when no article has an http or https link.

#### Scenario: One article
- **WHEN** the user chooses "Copy link" on an article
- **THEN** the clipboard contains that article's link

#### Scenario: Several articles
- **GIVEN** three articles with a web link are selected
- **WHEN** the user chooses "Copy links"
- **THEN** the clipboard contains their three links, one per line
