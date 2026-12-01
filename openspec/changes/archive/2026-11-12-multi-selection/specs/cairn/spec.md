# Spec Delta

## ADDED Requirements

### Requirement: Keep multiple articles
The system SHALL allow keeping the whole selection in a chosen cairn. Articles not yet kept are kept there; those already kept in another cairn are moved there with their note and tags. When only one cairn exists, the "Keep in cairn" action MUST keep the articles that are not yet kept, without asking for a cairn.

#### Scenario: Keep a mixed selection
- **GIVEN** the cairns "Watch" and "Read later" exist, and two unkept articles and one article kept in "Read later" are selected
- **WHEN** the user chooses "Keep in" then "Watch"
- **THEN** the three articles are in "Watch", and the moved article keeps its note and tags

#### Scenario: A single cairn
- **GIVEN** only one cairn exists and three unkept articles are selected
- **WHEN** the user chooses "Keep in cairn"
- **THEN** the three articles are kept in that cairn

### Requirement: Remove multiple articles from the cairn
The system SHALL offer "Remove from cairn" when all selected articles are kept, and then remove the whole selection. If at least one of them has a note or tags, the system MUST ask for a single confirmation for the whole batch, which states how many articles will lose their note or tags.

#### Scenario: Remove without notes
- **GIVEN** three kept articles with no note or tag are selected
- **WHEN** the user chooses "Remove from cairn"
- **THEN** the three articles are no longer kept, without confirmation

#### Scenario: Remove with notes
- **GIVEN** three kept articles are selected and two have a note
- **WHEN** the user chooses "Remove from cairn"
- **THEN** a single confirmation states that 2 articles will lose their note or tags, and the three are removed if the user confirms

#### Scenario: Partly unkept selection
- **WHEN** the selection contains at least one unkept article
- **THEN** "Remove from cairn" is not offered

### Requirement: Delete multiple orphan articles
The system SHALL allow deleting at once, after a single confirmation, a selection in which all articles have lost their subscription. When the selection contains at least one article from a followed subscription, deletion MUST NOT be offered.

#### Scenario: Delete three orphans
- **GIVEN** three articles whose subscription was deleted are selected
- **WHEN** the user chooses "Delete 3 articles…" or presses Delete, then confirms
- **THEN** the three articles are deleted

#### Scenario: Selection with a followed article
- **WHEN** the selection contains an article from a followed subscription
- **THEN** deletion is not offered and the Delete key has no effect
