## ADDED Requirements

### Requirement: Rename and delete a tag
The system SHALL offer "Rename…" and "Delete tag…" in the context menu of a sidebar tag. Renaming MUST apply to all cairns; a name already carried by another tag (case and accents ignored) MUST merge the two tags. Deletion MUST remove the tag from all articles, after a confirmation stating their number.

#### Scenario: Fix a typo
- **WHEN** the user renames the tag "swfit" to "swift", which does not exist yet
- **THEN** the articles that carried "swfit" carry "swift", in all cairns

#### Scenario: Merge two tags
- **GIVEN** some articles carry "AI" and others "artificial intelligence"
- **WHEN** the user renames "artificial intelligence" to "ai"
- **THEN** all these articles carry the single tag "AI"

#### Scenario: Delete a tag
- **WHEN** the user deletes the tag "draft" and confirms
- **THEN** no article carries this tag anymore and it disappears from the sidebar
