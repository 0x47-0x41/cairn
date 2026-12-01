# Spec Delta

## MODIFIED Requirements

### Requirement: Display the source's icon
The system SHALL display the subscription's icon in front of its name in the sidebar, to the left of each row of the article list, and in front of the source name in the header of the displayed article. The icon MUST be presented in a circle in the system's Liquid Glass style, without distorting its proportions. In the sidebar and the header, the circle MUST be the size of the text it accompanies.

#### Scenario: Sidebar
- **WHEN** the user views the list of subscriptions
- **THEN** each subscription is preceded by its icon

#### Scenario: Article list
- **WHEN** the user views an article list with the "Icons in the Article List" checkbox checked (default)
- **THEN** each row starts on the left with its source's icon in a circle

#### Scenario: Displayed article
- **WHEN** the user displays an article
- **THEN** the source name in the header is preceded by that source's icon

## ADDED Requirements

### Requirement: Hide the icon in the article list
The system SHALL allow hiding the icon on the article list rows from the "Icons in the Article List" checkbox in the View menu, checked by default. This choice MUST be kept from one launch to the next and MUST NOT affect the sidebar or the article header.

#### Scenario: Icons hidden in the list
- **WHEN** the user unchecks "Icons in the Article List"
- **THEN** the article list rows no longer show an icon, the unread dot stays displayed, and the sidebar and the article header keep their icons
