# backup Specification

## Purpose

Protects Cairn's subscriptions, articles, cairns and settings with a daily backup to a folder chosen by the user, for example in iCloud Drive, and allows restoring them if something goes wrong.

## Requirements

### Requirement: Choose the backup folder
The system SHALL offer, in a "Backup" section of Settings, the choice of a backup folder through the system folder picker. Access to that folder MUST be kept between launches. With no folder chosen, no automatic backup takes place.

#### Scenario: Choose a folder in iCloud Drive
- **WHEN** the user chooses the "Cairn" folder in their iCloud Drive
- **THEN** Settings show that folder, and a backup is written there right away

#### Scenario: No folder chosen
- **WHEN** no backup folder has been chosen
- **THEN** no backup is written, and Settings indicate that automatic backup is inactive

#### Scenario: Folder no longer accessible
- **GIVEN** the chosen folder has been deleted or access to it has been lost
- **WHEN** a backup is due
- **THEN** no backup is written and Settings display the error with the option to choose the folder again

### Requirement: Backup contents
A backup SHALL be a file containing the subscriptions (title, address, folder, icon, the "Always load full articles" and "Notify of new articles" options), the folders, the cairns with their color, all articles, kept or not, with their subscription, their read state, their presence in the "Read later" queue, and for kept ones their cairn, their note and their tags, as well as their summary and their full text, and the app settings. It MUST NOT contain the daily digests or the interface state.

#### Scenario: Kept article with note and tags
- **GIVEN** an article kept in the "Lectures" cairn, with a note and the "swift" tag
- **WHEN** a backup is written
- **THEN** the file contains that article with its cairn, its note and its tag

#### Scenario: Article not kept
- **GIVEN** an already read article that is not kept
- **WHEN** a backup is written
- **THEN** the file contains that article, marked as read

#### Scenario: Article in the queue
- **GIVEN** an article is in the "Read later" queue
- **WHEN** a backup is written and then restored
- **THEN** the article is back in the queue, in its place

#### Scenario: Cairn color
- **GIVEN** the "Pro" cairn is blue
- **WHEN** a backup is written and then restored
- **THEN** "Pro" is blue again

#### Scenario: Backup predating colors
- **WHEN** the user restores a backup written before colors existed
- **THEN** the restore succeeds and its cairns have no color

### Requirement: Daily backup
The system SHALL write a backup to the chosen folder when the last one is more than 24 hours old, at launch and for as long as the application is running, whether the window is open or closed. The system SHALL also offer "Back up now". A file is never left half-written.

#### Scenario: Launch after more than a day
- **GIVEN** the last backup is 30 hours old
- **WHEN** the user launches the application
- **THEN** a backup is written to the chosen folder

#### Scenario: Application kept open continuously
- **WHEN** the application stays open and 24 hours pass since the last backup
- **THEN** a new backup is written

#### Scenario: Back up now
- **WHEN** the user chooses "Back up now"
- **THEN** a backup is written right away and Settings display its date

### Requirement: Keep seven backups
The system SHALL keep the 7 most recent Cairn backups in the folder and delete the oldest ones after each successful backup. Other files in the folder MUST NOT be touched.

#### Scenario: Eighth backup
- **GIVEN** the folder contains 7 Cairn backups and another file
- **WHEN** a new backup is written
- **THEN** the oldest backup is deleted, and the other file remains

### Requirement: Restore a backup
The system SHALL offer "Restore…" in the Backup section of Settings. After a file is chosen and a confirmation announcing the replacement, the subscriptions, folders, cairns, articles and settings MUST be replaced by those of the backup, in their state at the time of the backup, then the feeds are refreshed. Daily digests are kept. An unreadable file MUST NOT modify anything.

#### Scenario: Restore onto an empty installation
- **GIVEN** a fresh installation, with no subscriptions
- **WHEN** the user restores a backup and confirms
- **THEN** the backup's subscriptions with their icons, folders, cairns, articles and settings are present, and articles published since arrive with the refresh

#### Scenario: Read state of articles not kept
- **GIVEN** a backup where one article that is not kept is read and another is unread
- **WHEN** the user restores it
- **THEN** the first is read and the second unread, as at the time of the backup

#### Scenario: Restore replaces existing data
- **GIVEN** a subscription absent from the backup
- **WHEN** the user restores the backup and confirms
- **THEN** that subscription no longer exists

#### Scenario: Cancel
- **WHEN** the user cancels the confirmation
- **THEN** nothing changes

#### Scenario: Unreadable file
- **WHEN** the user chooses a file that is not a Cairn backup
- **THEN** an error is displayed and no data is modified

#### Scenario: No duplicates on refresh
- **GIVEN** the backup contains articles, kept or not, from a subscription it also contains
- **WHEN** the restore is followed by the refresh of that subscription
- **THEN** each article appears only once and keeps the restored state
