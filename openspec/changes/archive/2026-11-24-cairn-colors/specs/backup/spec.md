# Spec Delta

## MODIFIED Requirements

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
