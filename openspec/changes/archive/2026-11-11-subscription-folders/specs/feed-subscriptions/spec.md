## ADDED Requirements

### Requirement: Organize subscriptions in folders
The system SHALL allow creating named folders and filing subscriptions in them, on a single level. A subscription MUST be in at most one folder; subscriptions without a folder stay at the root. Two folders MUST NOT have the same name (case and accents ignored). Each folder MUST display the total of unread articles of its subscriptions.

#### Scenario: Create a folder
- **WHEN** the user chooses "New folder…" and enters "Swift"
- **THEN** an empty folder "Swift" appears in the Subscriptions section

#### Scenario: Name already taken
- **WHEN** the user creates or renames a folder with the name "swift" while a folder "Swift" exists
- **THEN** no folder is created or renamed and the user is informed

#### Scenario: File by drag and drop
- **WHEN** the user drags a subscription onto the folder "Swift"
- **THEN** the subscription appears in "Swift" and is no longer at the root or in its previous folder

#### Scenario: File via the context menu
- **WHEN** the user chooses "Move to" > "No folder" on a filed subscription
- **THEN** the subscription goes back to the root of the Subscriptions section

#### Scenario: Folder counter
- **WHEN** the folder "Swift" contains two subscriptions with 3 and 4 unread articles
- **THEN** the folder displays 7

#### Scenario: Collapse a folder
- **WHEN** the user collapses the folder "Swift"
- **THEN** its subscriptions are hidden in the sidebar and its counter stays visible

### Requirement: Rename and delete a folder
The system SHALL allow renaming a folder and deleting it. Deleting a folder MUST keep its subscriptions and their articles, which go back to the root.

#### Scenario: Rename
- **WHEN** the user renames the folder "Swift" to "Apple"
- **THEN** the folder is called "Apple" and keeps its subscriptions

#### Scenario: Delete
- **WHEN** the user deletes a folder containing two subscriptions
- **THEN** the folder disappears, the two subscriptions are at the root with all their articles

## MODIFIED Requirements

### Requirement: Import an OPML file
The system SHALL allow importing an OPML file and creating a subscription for each feed it contains, including feeds nested in folders. Each new subscription MUST be filed in the top-level folder that contains it, created if it does not exist (same name, case and accents ignored); subfolders are merged into that folder. Feeds already followed MUST be ignored and keep their current folder.

#### Scenario: Import an OPML with folders
- **WHEN** the user imports an OPML containing feeds spread across folders
- **THEN** a subscription is created for each feed, filed in a folder with the same name as its top-level folder

#### Scenario: Subfolder
- **WHEN** the OPML contains a feed in the folder "Inner", itself in the folder "Swift"
- **THEN** the subscription is filed in the folder "Swift"

#### Scenario: Existing folder
- **WHEN** the OPML contains a folder "swift" and a folder "Swift" already exists
- **THEN** the new subscriptions are filed in "Swift" and no folder is added

#### Scenario: Reimport of the same file
- **WHEN** the user imports an OPML whose feeds are all already followed
- **THEN** no subscription is added, no subscription changes folder and the user sees the number of feeds ignored

#### Scenario: Unreadable OPML file
- **WHEN** the user imports a file that is not a valid OPML
- **THEN** no subscription is created and an error message is displayed

### Requirement: Export subscriptions as OPML
The system SHALL allow exporting all subscriptions to an OPML 2.0 file that the user saves wherever they wish. Each feed MUST appear in it with its name and URL, inside its folder if it has one.

#### Scenario: Export then reimport
- **WHEN** the user exports their subscriptions then reimports the file into an empty database
- **THEN** the same subscriptions are recreated, in the same folders
