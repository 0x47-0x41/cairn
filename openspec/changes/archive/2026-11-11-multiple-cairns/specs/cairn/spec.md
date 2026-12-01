## ADDED Requirements

### Requirement: Multiple cairns
The system SHALL allow creating named cairns, renaming them and deleting them. Two cairns MUST NOT have the same name (case and accents ignored). There MUST always be at least one cairn; otherwise, a "Cairn" cairn is created and receives the kept articles. Deleting a cairn MUST remove its articles from the cairn, with their note and tags, after a confirmation stating their number.

#### Scenario: Create a cairn
- **WHEN** the user creates a cairn named "Pro"
- **THEN** "Pro" appears in the Cairns section, empty

#### Scenario: Name already taken
- **WHEN** the user creates or renames a cairn with the name "pro" while a "Pro" cairn exists
- **THEN** no cairn is created or renamed and the user is informed

#### Scenario: First launch after the update
- **WHEN** the user launches the application with already kept articles and no cairn
- **THEN** a "Cairn" cairn contains all those articles, with their notes and tags

#### Scenario: Delete a cairn
- **WHEN** the user deletes the "Pro" cairn that contains 3 articles and confirms
- **THEN** "Pro" disappears and its 3 articles are no longer kept, with no note or tags

#### Scenario: Last cairn
- **WHEN** only one cairn remains
- **THEN** the delete action for that cairn is unavailable

### Requirement: Move an article between cairns
The system SHALL allow moving a kept article to another cairn. The move MUST preserve its note and tags.

#### Scenario: Move
- **WHEN** the user moves an annotated and tagged article from the "Perso" cairn to "Pro"
- **THEN** the article is no longer in "Perso", appears in "Pro" with its note and tags

## MODIFIED Requirements

### Requirement: Keep an article
The system SHALL allow keeping an article in a chosen cairn and no longer keeping it. A kept article MUST be in a single cairn. When only one cairn exists, keeping an article MUST put it in that cairn without asking for a choice. A kept article MUST remain available even if its subscription is deleted or if it disappears from the feed.

#### Scenario: Keep an article
- **WHEN** the user keeps an article in the "Pro" cairn
- **THEN** the article appears in the "Pro" view and in no other cairn

#### Scenario: A single cairn
- **WHEN** only one cairn exists and the user keeps an article
- **THEN** the article is kept in that cairn, without a choice menu

#### Scenario: No longer keep
- **WHEN** the user removes an article from its cairn
- **THEN** the article disappears from that cairn's view and is again subject to the purge

### Requirement: Cairn view
The system SHALL offer a view per cairn listing its kept articles, from the most recently kept to the oldest.

#### Scenario: Browsing the cairn
- **WHEN** the user opens the view of the "Pro" cairn
- **THEN** only the articles kept in "Pro" are listed, from the most recently kept to the oldest

### Requirement: Tags
The system SHALL allow adding and removing tags on a kept article, reusing the existing tags from all cairns. Tags MUST be case-insensitive ("Swift" and "swift" are the same tag). Under each cairn, the sidebar MUST only display the tags carried by the articles of that cairn.

#### Scenario: Adding an existing tag
- **WHEN** the user types the beginning of an already used tag, in this cairn or another
- **THEN** the existing tag is suggested

#### Scenario: Tags of a cairn
- **WHEN** the tag "swift" is only carried by articles of the "Pro" cairn
- **THEN** "swift" appears under "Pro" and not under the other cairns

#### Scenario: Filter by tag
- **WHEN** the user selects the tag "swift" under the "Pro" cairn
- **THEN** only the articles of "Pro" carrying that tag are displayed
