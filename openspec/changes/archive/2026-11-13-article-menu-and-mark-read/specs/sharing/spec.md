# Spec Delta

## ADDED Requirements

### Requirement: Copy the link
The system SHALL offer "Copy link" in an article's context menu and in the "Article" menu. The action MUST place the article's web link in the clipboard; for several articles, it is titled "Copy links" and places one link per line. It MUST be grayed out when no article has an http or https link.

#### Scenario: One article
- **WHEN** the user chooses "Copy link" on an article
- **THEN** the clipboard contains that article's link

#### Scenario: Several articles
- **GIVEN** three articles with a web link are selected
- **WHEN** the user chooses "Copy links"
- **THEN** the clipboard contains their three links, one per line
