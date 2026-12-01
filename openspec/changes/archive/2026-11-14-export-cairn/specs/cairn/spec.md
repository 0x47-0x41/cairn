## ADDED Requirements

### Requirement: Export a cairn as Markdown
The system SHALL offer, in the context menu of a cairn, "Export as Markdown…", which saves a `.md` file named after the cairn at the chosen location. The file MUST contain the cairn name then each article, from the most recently kept to the oldest: title as a link to the article, source, publication and keep dates, tags and note.

#### Scenario: Cairn with an annotated article
- **GIVEN** the cairn "Reading" contains an article tagged "swift" with the note "Read again"
- **WHEN** the user exports "Reading" as Markdown
- **THEN** the file "Reading.md" contains the article title as a link, the tag "swift" and the note "Read again"

#### Scenario: Empty cairn
- **WHEN** the user exports a cairn with no article
- **THEN** the file contains the cairn name and states that it contains no article

