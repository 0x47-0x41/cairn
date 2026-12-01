# Spec Delta

## ADDED Requirements

### Requirement: Search the current list
The system SHALL offer a search field in all sidebar views ("All articles", each subscription, Cairn and each tag). It MUST limit the list to the articles whose title, content, note or a tag contains the searched text, ignoring case and accents. The ⌘F shortcut MUST put the cursor in this field.

#### Scenario: Search in "All articles"
- **WHEN** the user searches for a word present in the title of an unkept article of "All articles"
- **THEN** that article appears in the results, and the articles that do not contain this word do not

#### Scenario: Search in a subscription
- **WHEN** the user searches for a word in a subscription's view
- **THEN** only the articles of that subscription that contain this word are listed

#### Scenario: Search in a note
- **WHEN** the user searches for a word that only appears in the note of a kept article
- **THEN** that article appears in the results

#### Scenario: Accent-free search
- **WHEN** the user searches for "deploiement" and an article in the list contains "Déploiement"
- **THEN** that article appears in the results

#### Scenario: Search and "Unread" filter
- **WHEN** the "Unread" filter is active and the user searches for a word
- **THEN** only the unread articles that contain this word are listed

#### Scenario: ⌘F shortcut
- **WHEN** the user presses ⌘F, whatever the displayed view
- **THEN** the cursor is placed in that view's search field, without changing view

#### Scenario: Entry change
- **WHEN** the user changes entry in the sidebar after a search
- **THEN** the search field is empty and the new list is complete
