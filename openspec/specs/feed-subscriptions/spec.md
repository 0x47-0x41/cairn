# feed-subscriptions Specification

## Purpose

Lets the user choose the sources of their reading: subscribe to RSS/Atom feeds, manage them, and exchange them with other readers through OPML.

## Requirements

### Requirement: Add a subscription by URL
The system SHALL let the user add a subscription from the URL of an RSS or Atom feed, or from the address of a site that declares one. Input MUST be done, on all devices, in an alert with a URL field, like "New folder". The system MUST verify that the retained URL returns a readable feed before saving the subscription, and use the feed title as the subscription name.

#### Scenario: Valid feed
- **WHEN** the user enters the URL of a valid RSS or Atom feed
- **THEN** the subscription is saved with the feed title and its articles appear

#### Scenario: Invalid or unreachable URL
- **WHEN** the user enters an unreachable URL, or a page that is not a feed and where no feed is found
- **THEN** no subscription is created and an error message explains the problem

#### Scenario: Feed already followed
- **WHEN** the user enters the URL of a feed they are already subscribed to, or that of a site whose only feed is already followed
- **THEN** no duplicate is created and the user is informed

### Requirement: List subscriptions
The system SHALL display the list of subscriptions with, for each, its name and its number of unread articles.

#### Scenario: Displaying the list
- **WHEN** the user opens the application with at least one subscription
- **THEN** each subscription appears with its name and its number of unread articles

### Requirement: Delete a subscription
The system SHALL let the user delete a subscription. Its unkept articles MUST be deleted; its articles kept in the cairn MUST be preserved.

#### Scenario: Deletion with kept articles
- **WHEN** the user deletes a subscription one of whose articles is kept
- **THEN** the subscription and its unkept articles disappear, the kept article stays in the cairn

### Requirement: Organize subscriptions into folders
The system SHALL let the user create named folders and put subscriptions in them, on a single level. A subscription MUST be in at most one folder; subscriptions without a folder stay at the root. Two folders MUST NOT have the same name (case and accents ignored). Each folder MUST display the total of unread articles of its subscriptions.

#### Scenario: Create a folder
- **WHEN** the user chooses "New folder…" and enters "Swift"
- **THEN** an empty folder "Swift" appears in the Subscriptions section

#### Scenario: Name already taken
- **WHEN** the user creates or renames a folder with the name "swift" while a folder "Swift" exists
- **THEN** no folder is created or renamed and the user is informed

#### Scenario: File by drag and drop
- **WHEN** the user drags a subscription onto the folder "Swift"
- **THEN** the subscription appears in "Swift" and is no longer at the root or in its former folder

#### Scenario: File through the context menu
- **WHEN** the user chooses "Move to" > "No folder" on a filed subscription
- **THEN** the subscription returns to the root of the Subscriptions section

#### Scenario: Folder counter
- **WHEN** the folder "Swift" contains two subscriptions with 3 and 4 unread articles
- **THEN** the folder shows 7

#### Scenario: Collapse a folder
- **WHEN** the user collapses the folder "Swift"
- **THEN** its subscriptions are hidden in the sidebar and its counter remains visible

### Requirement: Rename and delete a folder
The system SHALL let the user rename a folder and delete it. Deleting a folder MUST preserve its subscriptions and their articles, which return to the root.

#### Scenario: Rename
- **WHEN** the user renames the folder "Swift" to "Apple"
- **THEN** the folder is called "Apple" and keeps its subscriptions

#### Scenario: Delete
- **WHEN** the user deletes a folder containing two subscriptions
- **THEN** the folder disappears, the two subscriptions are at the root with all their articles

### Requirement: Import an OPML file
The system SHALL let the user import an OPML file and create a subscription for each feed it contains, including feeds nested in folders. Each new subscription MUST be filed in the top-level folder that contains it, created if it does not exist (same name, case and accents ignored); subfolders are merged into that folder. Already followed feeds MUST be ignored and keep their current folder.

#### Scenario: Import an OPML with folders
- **WHEN** the user imports an OPML containing feeds spread across folders
- **THEN** a subscription is created for each feed, filed in a folder with the same name as its top-level folder

#### Scenario: Subfolder
- **WHEN** the OPML contains a feed in the folder "Inner", itself in the folder "Swift"
- **THEN** the subscription is filed in the folder "Swift"

#### Scenario: Existing folder
- **WHEN** the OPML contains a folder "swift" and a folder "Swift" already exists
- **THEN** the new subscriptions are filed in "Swift" and no folder is added

#### Scenario: Re-import the same file
- **WHEN** the user imports an OPML whose feeds are all already followed
- **THEN** no subscription is added, no subscription changes folder and the user sees the number of ignored feeds

#### Scenario: Unreadable OPML file
- **WHEN** the user imports a file that is not a valid OPML
- **THEN** no subscription is created and an error message is displayed

### Requirement: Export subscriptions as OPML
The system SHALL let the user export all subscriptions to an OPML 2.0 file that the user saves wherever they wish. Each feed MUST appear in it with its name and its URL, inside its folder if it has one.

#### Scenario: Export then re-import
- **WHEN** the user exports their subscriptions then re-imports the file into an empty database
- **THEN** the same subscriptions are recreated, in the same folders

### Requirement: Select multiple subscriptions
The system SHALL let the user select several subscriptions in the sidebar (⌘-click, ⇧-click) and then list their articles together, from the most recent to the oldest, as for a folder. Only subscriptions can be selected together: adding another entry ("All articles", folder, cairn, tag, "Daily digests") to the selection MUST replace it with that single entry.

#### Scenario: Two subscriptions selected
- **WHEN** the user selects a subscription then ⌘-clicks a second one
- **THEN** the articles of both subscriptions are listed together from the most recent to the oldest, and no others

#### Scenario: Adding an entry that is not a subscription
- **GIVEN** two subscriptions are selected
- **WHEN** the user ⌘-clicks a folder
- **THEN** only that folder is selected

#### Scenario: Multiple selection not remembered
- **GIVEN** two subscriptions are selected
- **WHEN** the user quits then relaunches the app
- **THEN** the last entry selected alone before that selection is displayed

### Requirement: Move multiple subscriptions
The system SHALL let the user move the selected subscriptions at once to a folder or to the root, through the "Move to" context menu or by dragging the selection onto a folder.

#### Scenario: Move through the menu
- **GIVEN** three subscriptions are selected
- **WHEN** the user chooses "Move to" then the folder "Cloud" in the context menu of one of them
- **THEN** the three subscriptions are in "Cloud"

#### Scenario: Move by dragging
- **GIVEN** two subscriptions are selected
- **WHEN** the user drags one of them onto the folder "Blogs"
- **THEN** the two subscriptions are in "Blogs"

### Requirement: Delete multiple subscriptions
The system SHALL let the user delete the selected subscriptions at once after a single confirmation, which states their number. Each subscription is deleted like a single subscription: its unkept articles are deleted, its kept articles preserved.

#### Scenario: Delete three subscriptions
- **GIVEN** three subscriptions are selected
- **WHEN** the user chooses "Delete 3 subscriptions…" then confirms
- **THEN** the three subscriptions and their unkept articles are deleted, their kept articles stay in their cairn, and "All articles" is displayed

### Requirement: Discover a site's feed
The system SHALL, when the entered address returns a web page rather than a feed, look for the RSS, Atom or JSON Feed feeds it declares, then, if it declares none, try the site's usual locations (`/feed`, `/rss`, `/rss.xml`, `/feed.xml`, `/atom.xml`, `/index.xml`). A single feed found MUST be added directly.

#### Scenario: Site that declares its feed
- **GIVEN** the home page of `https://exemple.com` declares an Atom feed
- **WHEN** the user enters `https://exemple.com`
- **THEN** the subscription to that feed is created, with the feed title

#### Scenario: Feed at a usual location
- **GIVEN** a site's page declares no feed but `https://exemple.com/feed` is one
- **WHEN** the user enters the site address
- **THEN** the subscription to `https://exemple.com/feed` is created

#### Scenario: No feed found
- **WHEN** the user enters the address of a site that has no feed
- **THEN** no subscription is created and a message says that no feed was found on that site

### Requirement: Choose among multiple feeds
The system SHALL, when a page declares several feeds, offer them to the user with the title and address of each, and add only the one they choose. Already followed feeds MUST be flagged as such and MUST NOT be addable again.

#### Scenario: Articles and comments
- **GIVEN** a site declares a feed of articles and a feed of comments
- **WHEN** the user enters the site address
- **THEN** both feeds are offered and only the one they choose becomes a subscription

#### Scenario: Cancel the choice
- **WHEN** the user cancels the choice among several feeds
- **THEN** no subscription is created

### Requirement: Address without a scheme
The system SHALL accept an address entered without a scheme ("exemple.com" or "exemple.com/blog") by completing it with `https://`.

#### Scenario: Domain name only
- **WHEN** the user enters "exemple.com"
- **THEN** Cairn looks for the feed at `https://exemple.com`

### Requirement: Rename a subscription
The system SHALL offer "Rename…" in the context menu of a subscription. The new title MUST replace that of the feed in the sidebar, the article list and the articles already received, and MUST be kept on subsequent refreshes. An empty title MUST be rejected.

#### Scenario: Shorter title
- **WHEN** the user renames "Simon Willison's Weblog" to "Simon"
- **THEN** the sidebar and the rows of its articles show "Simon"

#### Scenario: Refresh
- **GIVEN** a renamed subscription
- **WHEN** its feeds are refreshed
- **THEN** it keeps the title chosen by the user

#### Scenario: Empty title
- **WHEN** the user submits an empty title
- **THEN** an error is displayed and the title does not change

### Requirement: Subscribe from a feed: link
The system SHALL open `feed:` links, in the form `feed:` followed by a full address or `feed://` followed by an address without a scheme, by showing "Add Subscription" pre-filled with the feed address. The subscription MUST be added only after the user confirms, like an entered address.

#### Scenario: Link with a full address
- **WHEN** the user opens the link `feed:https://exemple.com/rss`
- **THEN** Cairn comes to the foreground and offers to add `https://exemple.com/rss`

#### Scenario: Link without a scheme
- **WHEN** the user opens the link `feed://exemple.com/rss`
- **THEN** Cairn offers to add `exemple.com/rss`, completed to https like an entered address

### Requirement: Password-protected feed
The system SHALL, when the server of an added address requires authentication (HTTP 401), ask for a username and password then retry, and MUST offer "Credentials…" in a subscription's menu to change or remove them. The credentials MUST be stored in the macOS keychain, per site, sent as HTTP Basic with every request to that site, and MUST NOT appear in the backup.

#### Scenario: Adding a protected feed
- **WHEN** the user adds a feed whose server answers 401
- **THEN** Cairn asks for a username and password, then subscribes if the server accepts them

#### Scenario: Credentials removed
- **GIVEN** a subscription with credentials
- **WHEN** the user clears the username in "Credentials…"
- **THEN** the credentials are removed from the keychain and the next refresh fails with "This site requires a username and password."
