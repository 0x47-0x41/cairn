## ADDED Requirements

### Requirement: Quote a passage from the reader
The system SHALL allow, from the reading pane, appending the text selected in the article to the end of its note, as a Markdown quote: each line prefixed with `> `, separated from the previous text by an empty line. The "Highlight" action MUST be offered in the Edit menu, with the shortcut ⇧⌘H, and in the reader toolbar. Without selected text, it MUST leave the note unchanged.

#### Scenario: Quote in a kept article
- **GIVEN** a kept article has the note "To reread"
- **WHEN** the user selects "The cache expires after 5 minutes" in the article and presses ⇧⌘H
- **THEN** the note becomes "To reread", an empty line, then "> The cache expires after 5 minutes"

#### Scenario: Passage across several paragraphs
- **WHEN** the user quotes a passage of two paragraphs
- **THEN** each line of the passage starts with `> ` in the note

#### Scenario: No selection
- **WHEN** no text is selected in a kept article and the user presses ⇧⌘H
- **THEN** the note is unchanged

#### Scenario: From the toolbar
- **GIVEN** a kept article is displayed
- **WHEN** the user selects a passage and clicks the "Highlight" button of the toolbar
- **THEN** the passage is appended as a quote to the end of the note

#### Scenario: Toolbar without an article
- **WHEN** the reading pane displays no article, or several
- **THEN** the "Highlight" button is present and grayed out

### Requirement: Highlighting of quoted passages
The system SHALL highlight in the displayed article each passage quoted in its note (each block of consecutive lines starting with `> `), at its first occurrence, in a color distinct from the search one. The matching MUST ignore case, accents and differences in whitespace and line breaks, and find a passage that crosses links, formatting or paragraphs. The highlighting MUST follow the note without reloading the article.

#### Scenario: Reopening a quoted article
- **GIVEN** an article's note contains "> The cache expires after 5 minutes"
- **WHEN** the user opens the article
- **THEN** "The cache expires after 5 minutes" is highlighted in the article

#### Scenario: Right after the quote
- **WHEN** the user selects a passage and presses ⇧⌘H
- **THEN** the passage is highlighted in the article immediately

#### Scenario: Passage with a link or across two paragraphs
- **GIVEN** the note quotes a passage that contains a link and spans two paragraphs of the article
- **WHEN** the user opens the article
- **THEN** the whole passage is highlighted, link included

#### Scenario: Quote erased from the note
- **GIVEN** a quoted passage is highlighted in the displayed article
- **WHEN** the user erases the quote from the note
- **THEN** the passage is no longer highlighted

#### Scenario: Quote not found
- **GIVEN** the note contains a hand-edited quote that no longer appears in the article
- **WHEN** the user opens the article
- **THEN** the article is displayed without highlighting for this quote, and the other quotes stay highlighted

#### Scenario: With search
- **GIVEN** a quoted passage is highlighted and the user searches for a word it contains
- **WHEN** they then clear the search
- **THEN** the quoted passage stays highlighted

### Requirement: Hint in the empty note
The system SHALL display in the empty note of a kept article a hint of the quoting gesture: "Select a passage then ⇧⌘H to quote it here". The hint MUST disappear as soon as the note contains text.

#### Scenario: Empty note
- **GIVEN** a kept article without a note is displayed with the inspector
- **WHEN** the user looks at the Notes section
- **THEN** it displays "Select a passage then ⇧⌘H to quote it here"

#### Scenario: Filled note
- **WHEN** the user types a character in the empty note
- **THEN** the hint disappears

## REMOVED Requirements

### Requirement: Quote a passage in the note
**Reason**: The quoted passage now stays highlighted in the article, which the requirement forbade (scenario "No trace in the article"); OpenSpec does not allow removing a single scenario.
**Migration**: Replaced by "Quote a passage from the reader" (same behavior, plus the toolbar button) and "Highlighting of quoted passages".
