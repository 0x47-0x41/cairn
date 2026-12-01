# Spec Delta

## MODIFIED Requirements

### Requirement: Backup contents
A backup SHALL be a file containing the subscriptions (title, address, folder, icon, "Always load full articles" and "Notify of new articles" options), the folders, the cairns, all articles, kept or not, with their subscription, their read state, their presence in the "Read later" queue, and for kept ones their cairn, their note and their tags, as well as their summary and their full text, and the app's settings. It MUST NOT contain the daily digests or the interface state.

#### Scenario: Kept article with note and tags
- **GIVEN** an article kept in the cairn "Reading", with a note and the tag "swift"
- **WHEN** a backup is written
- **THEN** the file contains that article with its cairn, its note and its tag

#### Scenario: Unkept article
- **GIVEN** an unkept article already read
- **WHEN** a backup is written
- **THEN** the file contains that article, marked as read

#### Scenario: Article in the queue
- **GIVEN** an article is in the "Read later" queue
- **WHEN** a backup is written then restored
- **THEN** the article is in the queue again, at its place
