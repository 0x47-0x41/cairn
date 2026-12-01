# feed-icons Specification

## Purpose

Gives each source a visual cue, its site icon, to recognize at a glance where an article comes from in the sidebar, the article list and the reading pane.

## Requirements

### Requirement: Fetch a subscription's icon
The system SHALL fetch the site icon of each subscription, keeping the first source available in this order: the icon declared by the feed, the icons declared by the home page from largest to smallest, then the conventional locations `/apple-touch-icon.png` and `/favicon.ico`. An icon MUST be a readable and visible image (not nearly transparent); otherwise the next source is tried.

#### Scenario: Icon declared by the feed
- **WHEN** a feed declares an icon and that icon is a readable image
- **THEN** that icon becomes the subscription's icon

#### Scenario: Icon declared by the home page
- **WHEN** the feed does not declare an icon and the site's home page declares a readable one
- **THEN** that icon becomes the subscription's icon

#### Scenario: Conventional icon
- **WHEN** neither the feed nor the home page declares an icon and the site responds at `/apple-touch-icon.png` or, failing that, at `/favicon.ico` with a readable image
- **THEN** that icon becomes the subscription's icon

#### Scenario: Several declared icons
- **WHEN** the home page declares a small favicon and a larger icon
- **THEN** the larger one becomes the subscription's icon

#### Scenario: Nearly transparent icon
- **WHEN** the best declared icon has no pixel at least half opaque
- **THEN** it is ignored and the next source is tried

#### Scenario: No icon
- **WHEN** none of the sources provides a readable image
- **THEN** the subscription stays without an icon and no error is reported for that subscription

### Requirement: Keep and recheck the icon
The system SHALL keep a subscription's icon locally, to display it offline and without downloading it again at every launch. The system MUST look up the icon when the subscription is added, then recheck it during a refresh at most once every 7 days, whether or not the previous lookup succeeded. A failed lookup MUST NOT erase an icon already kept nor block the refresh of articles.

#### Scenario: Adding a subscription
- **WHEN** the user adds a subscription whose site has an icon
- **THEN** the icon is displayed for that subscription without waiting for the next refresh

#### Scenario: Offline
- **WHEN** the application starts without a network connection
- **THEN** the icons already fetched are displayed

#### Scenario: Spaced-out rechecks
- **WHEN** the user refreshes several times on the same day
- **THEN** each subscription's icon is looked up at most once over that period

#### Scenario: Site unreachable during a recheck
- **WHEN** the recheck of a subscription's icon fails while an icon was kept
- **THEN** the kept icon stays displayed and the subscription's articles are refreshed normally

### Requirement: Display the source's icon
The system SHALL display the subscription's icon before its name in the sidebar, at the left of each row of the article list, and before the source name in the header of the displayed article. The icon MUST be presented in a circle in the system's Liquid Glass style, without distorting its proportions. In the sidebar and the header, the circle MUST be the size of the text it accompanies.

#### Scenario: Sidebar
- **WHEN** the user views the list of subscriptions
- **THEN** each subscription is preceded by its icon

#### Scenario: Article list
- **WHEN** the user views an article list with the "Icons in the Article List" checkbox checked (the default)
- **THEN** each row starts at the left with its source's icon in a circle

#### Scenario: Displayed article
- **WHEN** the user displays an article
- **THEN** the source name in the header is preceded by that source's icon

### Requirement: Hide the icon in the article list
The system SHALL allow hiding the icon on the rows of the article list through the "Icons in the Article List" checkbox of the View menu, checked by default. This choice MUST be kept from one launch to the next and MUST NOT affect the sidebar or the article header.

#### Scenario: Icons hidden in the list
- **WHEN** the user unchecks "Icons in the Article List"
- **THEN** the article list rows no longer display an icon, the unread badge stays displayed, and the sidebar and the article header keep their icons

### Requirement: Icon fit in the circle
The system SHALL leave a margin between the icon and the edge of the circle, whatever the icon. A solid square icon MUST be cropped to a round shape; a cut-out icon MUST be centered as is.

#### Scenario: Solid square icon
- **WHEN** a source's icon is an image opaque up to the corners
- **THEN** it is cropped to a round shape, smaller than the circle, with a glass ring visible all around

#### Scenario: Cut-out logo
- **WHEN** a source's icon is a logo with a transparent background
- **THEN** it is centered in the circle without touching its edge

### Requirement: Icon size in the article list
The system SHALL give the icon circle, in the article list, the height of a row whose title takes two lines, and the same size on all rows.

#### Scenario: Titles of different lengths
- **WHEN** the list contains articles whose title fits on one line and others on two lines
- **THEN** all circles have the same size, equal to the height of a row with a two-line title

### Requirement: Generic fallback icon
The system SHALL display a generic icon, identical for all sources, wherever a source has no icon, so that names stay aligned.

#### Scenario: Subscription without an icon
- **WHEN** a subscription has no icon (not yet fetched, not found or unreadable)
- **THEN** the generic icon is displayed in its place in the sidebar, the article list and the article header

### Requirement: Icon of orphaned kept articles
The system SHALL keep, for each kept article, the icon of its source when its subscription is deleted, just as it already keeps the source's name.

#### Scenario: Deleting the subscription of a kept article
- **WHEN** the user deletes a subscription that had an icon and one of whose articles is kept
- **THEN** the kept article keeps displaying its source's icon in the cairn and in its header
