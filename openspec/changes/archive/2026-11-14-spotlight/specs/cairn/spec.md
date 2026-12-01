## ADDED Requirements

### Requirement: Kept articles in Spotlight
The system SHALL index in Spotlight each kept article, with its title, source, note, tags and the name of its cairn, and MUST keep the index up to date shortly after each change (keep, removal, note, tags, cairn, restore). Unkept articles MUST NOT be indexed. Choosing a result SHALL open Cairn on that article, in its cairn.

#### Scenario: Searching for a note
- **GIVEN** a kept article with the note "price comparison"
- **WHEN** the user searches for "comparison" in Spotlight
- **THEN** the article appears in the results

#### Scenario: Article removed from the cairn
- **WHEN** the user removes an article from its cairn
- **THEN** it disappears from the Spotlight results

#### Scenario: Opening a result
- **WHEN** the user chooses a kept article in Spotlight
- **THEN** Cairn comes to the front and displays that article in its cairn
