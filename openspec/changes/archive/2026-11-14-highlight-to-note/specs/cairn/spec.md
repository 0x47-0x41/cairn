## ADDED Requirements

### Requirement: Quote a passage in the note
The system SHALL allow, from the reading pane, appending the text selected in the article to the end of its note, as a Markdown quote: each line prefixed with `> `, separated from the previous text by a blank line. The "Highlight" action MUST be offered in the Edit menu, with the shortcut ⇧⌘H. With no selected text, it MUST leave the note unchanged. The passage MUST NOT stay highlighted in the article.

#### Scenario: Quote in a kept article
- **GIVEN** a kept article has the note "Read again"
- **WHEN** the user selects "The cache expires after 5 minutes" in the article and presses ⇧⌘H
- **THEN** the note becomes "Read again", a blank line, then "> The cache expires after 5 minutes"

#### Scenario: Passage spanning several paragraphs
- **WHEN** the user quotes a two-paragraph passage
- **THEN** each line of the passage starts with `> ` in the note

#### Scenario: No selection
- **WHEN** no text is selected in a kept article and the user presses ⇧⌘H
- **THEN** the note is unchanged

#### Scenario: No trace in the article
- **WHEN** the user quotes a passage then reopens the article
- **THEN** the passage is not highlighted in the article

### Requirement: Quote in an unkept article
The system SHALL keep an unkept article first before quoting a passage in it, following the rule of "Keep an article": without a choice when only one cairn exists; otherwise the action becomes "Highlight in" and offers the cairns, and ⇧⌘H MUST have no effect.

#### Scenario: Unkept article, a single cairn
- **GIVEN** only one cairn exists and the displayed article is not kept
- **WHEN** the user selects a passage and chooses "Highlight"
- **THEN** the article is kept in that cairn and its note contains the quoted passage

#### Scenario: Unkept article, several cairns
- **GIVEN** the cairns "Personal" and "Work" exist and the displayed article is not kept
- **WHEN** the user selects a passage and chooses "Highlight in" then "Work"
- **THEN** the article is kept in "Work" and its note contains the quoted passage

#### Scenario: Shortcut, several cairns
- **GIVEN** several cairns exist and the displayed article is not kept
- **WHEN** the user selects a passage and presses ⇧⌘H
- **THEN** the article is not kept and no note is created
