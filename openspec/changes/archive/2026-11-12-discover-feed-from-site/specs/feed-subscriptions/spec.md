# Spec Delta

## MODIFIED Requirements

### Requirement: Add a subscription by URL
The system SHALL allow adding a subscription from the URL of an RSS or Atom feed, or from the address of a site that declares one. The entry MUST be made, on all devices, in an alert with a URL field, like "New folder". The system MUST verify that the retained URL returns a readable feed before saving the subscription, and use the feed's title as the subscription's name.

#### Scenario: Valid feed
- **WHEN** the user enters the URL of a valid RSS or Atom feed
- **THEN** the subscription is saved with the feed's title and its articles appear

#### Scenario: Invalid or unreachable URL
- **WHEN** the user enters an unreachable URL, or a page that is not a feed and where no feed is found
- **THEN** no subscription is created and an error message explains the problem

#### Scenario: Feed already followed
- **WHEN** the user enters the URL of a feed they are already subscribed to, or that of a site whose only feed is already followed
- **THEN** no duplicate is created and the user is informed

## ADDED Requirements

### Requirement: Discover a site's feed
The system SHALL, when the entered address returns a web page rather than a feed, look for the RSS, Atom or JSON Feed feeds it declares, then, if it declares none, try the usual locations of the site (`/feed`, `/rss`, `/rss.xml`, `/feed.xml`, `/atom.xml`, `/index.xml`). A single feed found MUST be added directly.

#### Scenario: Site that declares its feed
- **GIVEN** the home page of `https://example.com` declares an Atom feed
- **WHEN** the user enters `https://example.com`
- **THEN** the subscription to that feed is created, with the feed's title

#### Scenario: Feed at a usual location
- **GIVEN** a site's page declares no feed but `https://example.com/feed` is one
- **WHEN** the user enters the site's address
- **THEN** the subscription to `https://example.com/feed` is created

#### Scenario: No feed found
- **WHEN** the user enters the address of a site that has no feed
- **THEN** no subscription is created and a message says that no feed was found on this site

### Requirement: Choose among several feeds
The system SHALL, when a page declares several feeds, offer them to the user with the title and address of each, and add only the one they choose. Feeds already followed MUST be marked as such and not be addable again.

#### Scenario: Articles and comments
- **GIVEN** a site declares a feed of articles and a feed of comments
- **WHEN** the user enters the site's address
- **THEN** both feeds are offered and only the one they choose becomes a subscription

#### Scenario: Cancel the choice
- **WHEN** the user cancels the choice among several feeds
- **THEN** no subscription is created

### Requirement: Address without scheme
The system SHALL accept an address entered without a scheme ("example.com" or "example.com/blog") by completing it with `https://`.

#### Scenario: Bare domain name
- **WHEN** the user enters "example.com"
- **THEN** Cairn looks for the feed at `https://example.com`
