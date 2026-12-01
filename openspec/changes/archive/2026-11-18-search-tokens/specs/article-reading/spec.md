# Spec Delta

## ADDED Requirements

### Requirement: Filter by search tokens
The system SHALL accept in the search field of an article list filter tokens: a source, a tag, "Unread", "Kept". It MUST suggest, while typing, the tokens that match the entered text, among the sources and tags of the articles in the displayed list. Tokens of the same type MUST widen the list, those of different types narrow it, and the searched text applies in addition.

#### Scenario: Source suggestion
- **GIVEN** the "All articles" list contains articles from the "Korben" subscription
- **WHEN** the user types "kor" in the search field
- **THEN** the "Korben" source token is suggested, and choosing it replaces the typed text with that token

#### Scenario: Type prefix
- **WHEN** the user types "tag:" in the search field
- **THEN** only tag tokens are suggested

#### Scenario: Source token
- **WHEN** the field contains the "Korben" source token
- **THEN** only the articles of that subscription are listed

#### Scenario: Two sources
- **WHEN** the field contains the "Korben" and "Xavki" source tokens
- **THEN** the articles of both are listed, and no others

#### Scenario: Types combined with text
- **WHEN** the field contains the "swift" tag token, the "Unread" token and the text "concurrency"
- **THEN** only the unread articles tagged "swift" that contain "concurrency" are listed

#### Scenario: "Kept" token
- **WHEN** the field contains the "Kept" token in "All articles"
- **THEN** only the kept articles are listed

#### Scenario: Tag regardless of case and accents
- **GIVEN** a kept article tagged "Sécurité" and another tagged "securite"
- **WHEN** the field contains the "Sécurité" tag token
- **THEN** both articles are listed

#### Scenario: Daily digests
- **WHEN** the user searches in the "Daily digests" view
- **THEN** no token is suggested and the search covers the text only

## MODIFIED Requirements

### Requirement: Search the current list
The system SHALL offer a search field in all sidebar views ("All articles", each subscription, Cairn and each tag). It MUST limit the list to the articles whose title, content, note or a tag contains the searched text, ignoring case and accents. The ⌘F shortcut MUST place the cursor in this field.

#### Scenario: Search in "All articles"
- **WHEN** the user searches a word present in the title of an unkept article of "All articles"
- **THEN** that article is in the results, and the articles that do not contain this word are not

#### Scenario: Search in a subscription
- **WHEN** the user searches a word in a subscription's view
- **THEN** only the articles of that subscription that contain this word are listed

#### Scenario: Search in a note
- **WHEN** the user searches a word that appears only in the note of a kept article
- **THEN** that article is in the results

#### Scenario: Search without accents
- **WHEN** the user searches "deploiement" and an article in the list contains "Déploiement"
- **THEN** that article is in the results

#### Scenario: Search and "Unread" filter
- **WHEN** the "Unread" filter is active and the user searches a word
- **THEN** only the unread articles that contain this word are listed

#### Scenario: ⌘F shortcut
- **WHEN** the user presses ⌘F, whatever view is displayed
- **THEN** the cursor is placed in the search field of that view, without changing view

#### Scenario: Entry change
- **WHEN** the user changes entry in the sidebar after a search
- **THEN** the search field is empty, with no text or token, and the new list is complete
