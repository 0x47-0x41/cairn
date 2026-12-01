## ADDED Requirements

### Requirement: Unread badge on the Dock icon
The system SHALL display on the Dock icon the number of unread articles, the same as that of "All articles", with the window open or closed. No badge is displayed when there is no unread article.

#### Scenario: Unread articles
- **WHEN** the "All articles" list contains 7 unread articles
- **THEN** Cairn's icon in the Dock shows 7

#### Scenario: Reading an article
- **WHEN** the user reads an unread article
- **THEN** the badge decreases by 1

#### Scenario: New articles with the window closed
- **GIVEN** the application runs with no window open
- **WHEN** a refresh brings 3 new articles
- **THEN** the badge increases by 3

#### Scenario: Everything read
- **WHEN** no article is unread
- **THEN** the Dock icon shows no badge

### Requirement: Badge setting
The system SHALL offer in the Display section of Settings a "Badge on the icon" switch, enabled by default. When disabled, the Dock icon MUST NOT show a badge. macOS only shows the badge with badge authorization: when the switch is turned on, the system MUST request it, and MUST flag in Settings that it was denied.

#### Scenario: First launch
- **WHEN** the user launches the application for the first time
- **THEN** macOS asks for Cairn's notification authorization, badges included

#### Scenario: Badges denied
- **GIVEN** Cairn's badges are turned off in System Settings
- **WHEN** the user opens Settings with "Badge on the icon" enabled
- **THEN** a text says badges are turned off and how to allow them

#### Scenario: Disable the badge
- **WHEN** the user disables "Badge on the icon"
- **THEN** the badge disappears from the Dock icon immediately

#### Scenario: Re-enable the badge
- **WHEN** the user re-enables "Badge on the icon" while 7 articles are unread
- **THEN** the Dock icon shows 7 immediately
