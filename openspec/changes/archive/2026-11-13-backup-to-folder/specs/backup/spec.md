## Purpose

Protects Cairn's subscriptions, articles, cairns and settings with a daily backup to a folder chosen by the user, for example in iCloud Drive, and allows restoring them in case of a problem.

## ADDED Requirements

### Requirement: Choose the backup folder
The system SHALL offer, in a "Backup" section of Settings, the choice of a backup folder, through the system's folder-choice window. Access to this folder MUST be kept between launches. With no folder chosen, no automatic backup takes place.

#### Scenario: Choose a folder in iCloud Drive
- **WHEN** the user chooses the "Cairn" folder of their iCloud Drive
- **THEN** Settings display this folder, and a backup is written there immediately

#### Scenario: No folder chosen
- **WHEN** no backup folder has been chosen
- **THEN** no backup is written, and Settings indicate that automatic backup is inactive

#### Scenario: Folder became inaccessible
- **GIVEN** the chosen folder has been deleted or access to it has been lost
- **WHEN** a backup is due
- **THEN** no backup is written and Settings display the error with the possibility of choosing the folder again

### Requirement: Backup contents
A backup SHALL be a file containing the subscriptions (title, address, folder, icon, "Always load full articles" option), the folders, the cairns, all articles, kept or not, with their subscription, their read state, and for kept ones their cairn, their note and their tags, as well as their summary and their full text, and the app's settings. It MUST NOT contain the daily digests or the interface state.

#### Scenario: Kept article with note and tags
- **GIVEN** an article kept in the cairn "Readings", with a note and the tag "swift"
- **WHEN** a backup is written
- **THEN** the file contains this article with its cairn, its note and its tag

#### Scenario: Unkept article
- **GIVEN** an unkept article already read
- **WHEN** a backup is written
- **THEN** the file contains this article, marked as read

### Requirement: Daily backup
The system SHALL write a backup to the chosen folder when the last one is more than 24 hours old, at launch and as long as the application is running, window open or closed. The system SHALL also offer "Back up now". A file is never left half-written.

#### Scenario: Launch after more than a day
- **GIVEN** the last backup is 30 hours old
- **WHEN** the user launches the application
- **THEN** a backup is written to the chosen folder

#### Scenario: Application open continuously
- **WHEN** the application stays open and 24 hours pass since the last backup
- **THEN** a new backup is written

#### Scenario: Back up now
- **WHEN** the user chooses "Back up now"
- **THEN** a backup is written immediately and Settings display its date

### Requirement: Keep seven backups
The system SHALL keep in the folder the 7 most recent Cairn backups and delete the older ones after each successful backup. Other files in the folder MUST NOT be touched.

#### Scenario: Eighth backup
- **GIVEN** the folder contains 7 Cairn backups and another file
- **WHEN** a new backup is written
- **THEN** the oldest backup is deleted, and the other file stays

### Requirement: Restore a backup
The system SHALL offer "Restore…" in the Backup section of Settings. After the choice of a file and a confirmation announcing the replacement, the subscriptions, folders, cairns, articles and settings MUST be replaced by those of the backup, in their state at the time of the backup, then the feeds are refreshed. Daily digests are kept. An unreadable file MUST change nothing.

#### Scenario: Restore on an empty installation
- **GIVEN** a fresh installation, with no subscription
- **WHEN** the user restores a backup and confirms
- **THEN** the subscriptions with their icons, folders, cairns, articles and settings from the backup are present, and the articles published since arrive with the refresh

#### Scenario: Read state of unkept articles
- **GIVEN** a backup where one unkept article is read and another unread
- **WHEN** the user restores it
- **THEN** the first is read and the second unread, as at the time of the backup

#### Scenario: Restore replaces the existing data
- **GIVEN** a subscription absent from the backup
- **WHEN** the user restores the backup and confirms
- **THEN** this subscription no longer exists

#### Scenario: Cancel
- **WHEN** the user cancels the confirmation
- **THEN** nothing changes

#### Scenario: Unreadable file
- **WHEN** the user chooses a file that is not a Cairn backup
- **THEN** an error is displayed and no data is modified

#### Scenario: No duplicate on refresh
- **GIVEN** the backup contains articles, kept or not, of a subscription that it also contains
- **WHEN** the restore is followed by the refresh of that subscription
- **THEN** each article appears only once and keeps the restored state
