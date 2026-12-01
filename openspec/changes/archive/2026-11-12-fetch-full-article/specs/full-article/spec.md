# Spec Delta

## Purpose

Lets you read in Cairn the full text of an article whose feed only provides an excerpt, by fetching the main content of its web page, on demand or automatically for a subscription.

## ADDED Requirements

### Requirement: Load the full article
The system SHALL offer, in the reading pane of an article that has a web link, a "Load the full article" action. It downloads the article's page, extracts the main content (without navigation, ads or comments) and displays it in place of the feed content, with the same rendering. During loading, the pane MUST show progress and remain readable.

#### Scenario: Feed that only gives an excerpt
- **GIVEN** an article's feed only provides the first lines
- **WHEN** the user chooses "Load the full article"
- **THEN** the full text of the article is displayed in the pane, without the site's menus or ads

#### Scenario: Article without a web link
- **WHEN** the displayed article has no http or https link
- **THEN** the "Load the full article" action is unavailable

### Requirement: Full load failure
The system SHALL, when the page cannot be downloaded or no main content is found in it, keep the feed content displayed and indicate the failure in the pane, with the option to try again or open the article in the browser.

#### Scenario: Site unreachable
- **GIVEN** the device is offline
- **WHEN** the user chooses "Load the full article"
- **THEN** the feed content stays displayed and a message says the full article could not be loaded

#### Scenario: Page without main content
- **WHEN** the article's page contains no text identifiable as an article
- **THEN** the feed content stays displayed and a message says so

### Requirement: Keep the full text
The system SHALL keep the loaded full text with the article, display it at every new viewing without downloading it again, and delete it with the article. The user MUST be able to go back to the content provided by the feed, then display the full text again.

#### Scenario: New viewing
- **GIVEN** an article's full text has been loaded
- **WHEN** the user displays another article then comes back to this one, offline
- **THEN** the full text is displayed

#### Scenario: Go back to the feed content
- **GIVEN** an article's full text is displayed
- **WHEN** the user chooses "Show the feed content"
- **THEN** the content provided by the feed is displayed, and "Show the full article" displays the full text again without a download

### Requirement: Automatic full article per subscription
The system SHALL offer in a subscription's context menu an "Always load full articles" option, disabled by default. When it is enabled, the full text of the new articles of that subscription MUST be fetched after each refresh, without blocking the refresh of the other subscriptions; a failure leaves the feed content.

#### Scenario: New article from a full-mode subscription
- **GIVEN** the option is enabled for a subscription
- **WHEN** a refresh brings a new article from that subscription
- **THEN** its full text is displayed from its first viewing, with no user action

#### Scenario: Articles already present
- **WHEN** the user enables the option on a subscription
- **THEN** only the articles that arrived after activation are loaded automatically

### Requirement: Full text security
The system MUST display the full text with the same protections as the feed content: no page script is run, only remote images are loaded, and links open in the browser. The download MUST NOT send cookies or browser credentials.

#### Scenario: Page with scripts
- **GIVEN** an article's page contains scripts and iframes
- **WHEN** its full text is displayed
- **THEN** no script runs and the iframes are not loaded
