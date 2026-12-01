# Spec Delta

## ADDED Requirements

### Requirement: Next and previous article by keyboard
The system SHALL open, when the article list has focus, the article that follows the current article in the displayed list (lower) with `k`, and the one that precedes it (higher) with `j`, like a click: the article is displayed, marked as read, and the list scrolls to it. At the end of the list, the system MUST play the alert sound and change nothing. In selection mode, these keys MUST NOT act.

#### Scenario: Next article
- **GIVEN** the current article is the second of the list
- **WHEN** the user presses `k`
- **THEN** the third article is displayed, marked as read, and the list scrolls to it

#### Scenario: Previous article
- **GIVEN** the current article is the second of the list
- **WHEN** the user presses `j`
- **THEN** the first article is displayed

#### Scenario: End of the list
- **GIVEN** the current article is the last of the list
- **WHEN** the user presses `k`
- **THEN** the alert sound plays and the current article stays displayed

#### Scenario: No current article
- **GIVEN** no article is selected in a non-empty list
- **WHEN** the user presses `j` or `k`
- **THEN** the first article of the list is displayed

#### Scenario: Selection mode
- **WHEN** the list is in selection mode and the user presses `j`
- **THEN** nothing changes

### Requirement: Keep by keyboard
The system SHALL, when the article list has focus and a single article is displayed, keep this article with `s`, or remove it from its cairn if it is already kept, with the same confirmation as "Remove from cairn" for an article that has a note or tags. With several cairns, the article MUST be kept in the last used cairn, that of the most recently kept article, and failing that in the first cairn in alphabetical order.

#### Scenario: Keep with a single cairn
- **GIVEN** a single cairn and a displayed article that is not kept
- **WHEN** the user presses `s`
- **THEN** the article is kept in this cairn

#### Scenario: Last used cairn
- **GIVEN** two cairns "Watchlist" and "Readings", and the most recently kept article is in "Readings"
- **WHEN** the user presses `s` on an article that is not kept
- **THEN** the article is kept in "Readings"

#### Scenario: No article kept yet
- **GIVEN** two cairns "Watchlist" and "Readings" and no kept article
- **WHEN** the user presses `s`
- **THEN** the article is kept in "Readings", first in alphabetical order

#### Scenario: Remove a kept article
- **GIVEN** the displayed article is kept, with no note or tag
- **WHEN** the user presses `s`
- **THEN** the article is removed from its cairn

#### Scenario: Remove an annotated article
- **GIVEN** the displayed article is kept and has a note
- **WHEN** the user presses `s`
- **THEN** a confirmation announces that its notes and tags will be lost, and the article stays kept until it is accepted
