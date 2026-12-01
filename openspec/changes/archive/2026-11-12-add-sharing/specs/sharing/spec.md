# Spec Delta

## Purpose

Allows sending a Cairn article to other apps (Messages, Mail, Notes…) through the system Share button.

## ADDED Requirements

### Requirement: Share an article
The system SHALL offer a "Share" action in the reading pane toolbar and in an article's context menu. It opens the system share sheet with the article's title and link. The action MUST be unavailable for an article without an http or https link.

#### Scenario: Send an article by Messages
- **WHEN** the user chooses "Share" on an article, then Messages
- **THEN** a message is prepared with the article's title and link

#### Scenario: Article without a web link
- **WHEN** the article has no http or https link
- **THEN** the "Share" action is unavailable
