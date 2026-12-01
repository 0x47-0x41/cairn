# Spec Delta

## ADDED Requirements

### Requirement: Highlight the searched term
During a search, the system SHALL highlight the searched term in the list and in the displayed article, by the same rule as the search (ignoring case and accents). A row whose title does not contain the term MUST display a short excerpt around its first occurrence in the content, the note or the tags. Highlighting MUST NOT run any script from the article.

#### Scenario: Term in the title
- **WHEN** the user searches for a word present in an article's title
- **THEN** that word is highlighted in the row's title, with no additional excerpt

#### Scenario: Term outside the title
- **WHEN** the user searches for a word present in an article's content, note or a tag, but not in its title
- **THEN** the row displays under the title a short excerpt around the first occurrence, with the word highlighted

#### Scenario: Accent-insensitive highlighting
- **WHEN** the user searches for "deploiement" and an article contains "Déploiement"
- **THEN** "Déploiement" is highlighted

#### Scenario: Displayed article
- **WHEN** the user displays an article during a search
- **THEN** all occurrences of the term are highlighted in its title and content, and the content scrolls to the first one

#### Scenario: End of the search
- **WHEN** the user clears the searched text
- **THEN** the highlighting and the excerpts disappear from the list and the article

