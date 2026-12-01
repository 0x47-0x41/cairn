# cairn Specification

## Purpose

The cairn durably keeps the articles the user deems worth remembering, with their own notes and tags, and lets them find those articles again through search.

## Requirements

### Requirement: Keep an article
The system SHALL let the user keep an article in a chosen cairn and stop keeping it. A kept article MUST be in a single cairn. When only one cairn exists, keeping an article MUST put it in that cairn without asking for a choice. A kept article MUST remain available even if its subscription is deleted or it disappears from the feed.

#### Scenario: Keep an article
- **WHEN** the user keeps an article in the cairn "Work"
- **THEN** the article appears in the view of "Work" and in no other cairn

#### Scenario: Only one cairn
- **WHEN** only one cairn exists and the user keeps an article
- **THEN** the article is kept in that cairn, without a choice menu

#### Scenario: Stop keeping
- **WHEN** the user removes an article from their cairn
- **THEN** the article disappears from the view of that cairn and is subject to the purge again

### Requirement: Multiple cairns
The system SHALL let the user create named cairns, rename them and delete them. Two cairns MUST NOT have the same name (case and accents ignored). At least one cairn MUST always exist; failing that, a cairn "Cairn" is created and receives the kept articles. Deleting a cairn MUST remove its articles from the cairn, along with their note and tags, after a confirmation stating their number.

#### Scenario: Create a cairn
- **WHEN** the user creates a cairn named "Work"
- **THEN** "Work" appears in the Cairns section, empty

#### Scenario: Name already taken
- **WHEN** the user creates or renames a cairn with the name "work" while a cairn "Work" exists
- **THEN** no cairn is created or renamed and the user is informed

#### Scenario: First launch after the update
- **WHEN** the user launches the application with articles already kept and no cairn
- **THEN** a cairn "Cairn" contains all those articles, with their notes and tags

#### Scenario: Delete a cairn
- **WHEN** the user deletes the cairn "Work" that contains 3 articles and confirms
- **THEN** "Work" disappears and its 3 articles are no longer kept, with no note or tag

#### Scenario: Last cairn
- **WHEN** only one cairn remains
- **THEN** the delete action for that cairn is unavailable

### Requirement: Move an article between cairns
The system SHALL let the user move a kept article to another cairn. The move MUST preserve its note and tags.

#### Scenario: Move
- **WHEN** the user moves an annotated and tagged article from the cairn "Personal" to "Work"
- **THEN** the article is no longer in "Personal" and appears in "Work" with its note and tags

### Requirement: Delete an orphan article
The system SHALL let the user manually delete, after confirmation, an article whose subscription has been deleted, whether kept or not. An article from a followed subscription MUST NOT be manually deletable, because the next refresh would recreate it.

#### Scenario: Delete an orphan article
- **WHEN** the user deletes an article whose subscription has been deleted and confirms
- **THEN** the article disappears permanently, with its note and tags

#### Scenario: Article from a followed subscription
- **WHEN** the user opens the context menu of an article from a followed subscription
- **THEN** no delete action is offered

### Requirement: Cairn view
The system SHALL offer a view per cairn listing its kept articles, from the most recently kept to the oldest.

#### Scenario: Browsing the cairn
- **WHEN** the user opens the view of the cairn "Work"
- **THEN** only the articles kept in "Work" are listed, from the most recently kept to the oldest

### Requirement: Personal note
The system SHALL let the user write and edit a free-text note on a kept article. The note MUST be saved without any explicit save action.

#### Scenario: Entering a note
- **WHEN** the user writes a note on a kept article then relaunches the application
- **THEN** the note is still there

#### Scenario: Removing an annotated article
- **WHEN** the user removes from the cairn an article that has a note
- **THEN** a confirmation is requested before the note is lost

### Requirement: Tags
The system SHALL let the user add and remove tags on a kept article, reusing the existing tags from all cairns. Tags MUST be case-insensitive ("Swift" and "swift" are the same tag). Under each cairn, the sidebar MUST show only the tags carried by the articles of that cairn.

#### Scenario: Adding an existing tag
- **WHEN** the user types the beginning of a tag already in use, in this cairn or another
- **THEN** the existing tag is suggested

#### Scenario: Tags of a cairn
- **WHEN** the tag "swift" is carried only by articles of the cairn "Work"
- **THEN** "swift" appears under "Work" and not under the other cairns

#### Scenario: Filter by tag
- **WHEN** the user selects the tag "swift" under the cairn "Work"
- **THEN** only the articles of "Work" carrying that tag are shown

### Requirement: Keep multiple articles
The system SHALL let the user keep the whole selection in a chosen cairn. Articles not yet kept are kept there; those already kept in another cairn are moved there with their note and tags. When only one cairn exists, the "Keep in cairn" action MUST keep the articles that are not yet kept, without asking for a cairn.

#### Scenario: Keep a mixed selection
- **GIVEN** the cairns "Watch" and "Read later" exist, and two unkept articles and one article kept in "Read later" are selected
- **WHEN** the user chooses "Keep" then "Watch"
- **THEN** the three articles are in "Watch", and the moved article keeps its note and tags

#### Scenario: Only one cairn
- **GIVEN** only one cairn exists and three unkept articles are selected
- **WHEN** the user chooses "Keep in cairn"
- **THEN** the three articles are kept in that cairn

### Requirement: Remove multiple articles from the cairn
The system SHALL offer "Remove from cairn" when all the selected articles are kept, and then remove the whole selection. If at least one of them has a note or tags, the system MUST ask for a single confirmation for the whole batch, stating how many articles will lose their note or tags.

#### Scenario: Remove without notes
- **GIVEN** three kept articles with no note or tag are selected
- **WHEN** the user chooses "Remove from cairn"
- **THEN** the three articles are no longer kept, without confirmation

#### Scenario: Remove with notes
- **GIVEN** three kept articles are selected and two have a note
- **WHEN** the user chooses "Remove from cairn"
- **THEN** a single confirmation states that 2 articles will lose their note or tags, and all three are removed if the user confirms

#### Scenario: Partly unkept selection
- **WHEN** the selection contains at least one unkept article
- **THEN** "Remove from cairn" is not offered

### Requirement: Delete multiple orphan articles
The system SHALL let the user delete at once, after a single confirmation, a selection in which all the articles have lost their subscription. When the selection contains at least one article from a followed subscription, deletion MUST NOT be offered.

#### Scenario: Delete three orphans
- **GIVEN** three articles whose subscription has been deleted are selected
- **WHEN** the user chooses "Delete 3 articles…" or presses Delete, then confirms
- **THEN** the three articles are deleted

#### Scenario: Selection with a followed article
- **WHEN** the selection contains an article from a followed subscription
- **THEN** deletion is not offered and the Delete key has no effect

### Requirement: Article inspector
The system SHALL show the note and tags of the article being read in an inspector to the right of the reading pane, and not below the article. The inspector MUST open and close through a button in the reading pane toolbar and through a command in the View menu, and its open or closed state MUST be kept between launches. It is open by default.

#### Scenario: Kept article
- **GIVEN** the inspector is open
- **WHEN** the user reads a kept article
- **THEN** the inspector shows its cairn, the date it was kept, its notes under the title "Notes" and its tags

#### Scenario: Unkept article
- **GIVEN** the inspector is open
- **WHEN** the user reads an unkept article
- **THEN** the inspector says the article must be kept to add notes and tags to it, and offers to keep it

#### Scenario: Close the inspector
- **WHEN** the user closes the inspector then relaunches the application
- **THEN** the inspector is closed and the article takes the full width of the reading pane

#### Scenario: Change cairn from the inspector
- **GIVEN** the cairns "Personal" and "Work" exist and the article is kept in "Personal"
- **WHEN** the user chooses "Work" in the inspector
- **THEN** the article moves to "Work" with its notes and tags

#### Scenario: Tags as capsules
- **WHEN** the user adds the tag "swift" in the inspector
- **THEN** "swift" appears as a capsule in system colors, with a button to remove it

### Requirement: Rename and delete a tag
The system SHALL offer "Rename…" and "Delete tag…" in the context menu of a sidebar tag. Renaming MUST apply to all cairns; a name already carried by another tag (case and accents ignored) MUST merge the two tags. Deletion MUST remove the tag from all articles, after a confirmation stating their number.

#### Scenario: Fix a typo
- **WHEN** the user renames the tag "swfit" to "swift", which does not exist yet
- **THEN** the articles that carried "swfit" carry "swift", in all cairns

#### Scenario: Merge two tags
- **GIVEN** some articles carry "AI" and others "artificial intelligence"
- **WHEN** the user renames "artificial intelligence" to "ai"
- **THEN** all those articles carry the single tag "AI"

#### Scenario: Delete a tag
- **WHEN** the user deletes the tag "draft" and confirms
- **THEN** no article carries that tag any more and it disappears from the sidebar

### Requirement: Export a cairn as Markdown
The system SHALL offer, in the context menu of a cairn, "Export as Markdown…", which saves a `.md` file named after the cairn at the chosen location. The file MUST contain the cairn name then each article, from the most recently kept to the oldest: title as a link to the article, source, publication and keep dates, tags and note.

#### Scenario: Cairn with an annotated article
- **GIVEN** the cairn "Reading" contains an article tagged "swift" with the note "Read again"
- **WHEN** the user exports "Reading" as Markdown
- **THEN** the file "Reading.md" contains the article title as a link, the tag "swift" and the note "Read again"

#### Scenario: Empty cairn
- **WHEN** the user exports a cairn with no article
- **THEN** the file contains the cairn name and states that it contains no article

### Requirement: Kept articles in Spotlight
The system SHALL index in Spotlight each kept article, with its title, source, note, tags and the name of its cairn, and MUST keep the index up to date shortly after each change (keep, removal, note, tags, cairn, restore). Unkept articles MUST NOT be indexed. Choosing a result SHALL open Cairn on that article, in its cairn.

#### Scenario: Searching a note
- **GIVEN** a kept article with the note "price comparison"
- **WHEN** the user searches "comparison" in Spotlight
- **THEN** the article is among the results

#### Scenario: Article removed from the cairn
- **WHEN** the user removes an article from their cairn
- **THEN** it disappears from the Spotlight results

#### Scenario: Opening a result
- **WHEN** the user chooses a kept article in Spotlight
- **THEN** Cairn comes to the foreground and shows that article in its cairn

### Requirement: Quote in an unkept article
The system SHALL first keep an unkept article before quoting a passage in it, following the rule of "Keep an article": without a choice when only one cairn exists; otherwise the "Highlight" action offers the cairns, and ⇧⌘H MUST have no effect.

#### Scenario: Unkept article, only one cairn
- **GIVEN** only one cairn exists and the displayed article is not kept
- **WHEN** the user selects a passage and chooses "Highlight"
- **THEN** the article is kept in that cairn and its note contains the quoted passage

#### Scenario: Unkept article, multiple cairns
- **GIVEN** the cairns "Personal" and "Work" exist and the displayed article is not kept
- **WHEN** the user selects a passage and chooses "Highlight" then "Work"
- **THEN** the article is kept in "Work" and its note contains the quoted passage

#### Scenario: Shortcut, multiple cairns
- **GIVEN** several cairns exist and the displayed article is not kept
- **WHEN** the user selects a passage and presses ⇧⌘H
- **THEN** the article is not kept and no note is created

### Requirement: Quote a passage from the reader
The system SHALL let the user, from the reading pane, append the text selected in the article to the end of its note, as a Markdown quote: each line prefixed with `> `, separated from the previous text by a blank line. The "Highlight" action MUST be offered in the Edit menu, with the shortcut ⇧⌘H, and in the reader toolbar. With no selected text, it MUST leave the note unchanged.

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

#### Scenario: From the toolbar
- **GIVEN** a kept article is displayed
- **WHEN** the user selects a passage and clicks the "Highlight" toolbar button
- **THEN** the passage is appended as a quote to the end of the note

#### Scenario: Toolbar without an article
- **WHEN** the reading pane shows no article, or several
- **THEN** the "Highlight" button is present and greyed out

### Requirement: Highlight of quoted passages
The system SHALL highlight in the displayed article each passage quoted in its note (each block of consecutive lines starting with `> `), at its first occurrence, in a color distinct from that of search. The search MUST ignore case, accents and differences in whitespace and line breaks, and find a passage that crosses links, formatting or paragraphs. The highlight MUST follow the note without reloading the article.

#### Scenario: Reopen a quoted article
- **GIVEN** an article's note contains "> The cache expires after 5 minutes"
- **WHEN** the user opens the article
- **THEN** "The cache expires after 5 minutes" is highlighted in the article

#### Scenario: Right after quoting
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
- **THEN** the article is shown without a highlight for that quote, and the other quotes remain highlighted

#### Scenario: With search
- **GIVEN** a quoted passage is highlighted and the user searches for a word it contains
- **WHEN** then they clear the search
- **THEN** the quoted passage remains highlighted

### Requirement: Hint in the empty note
The system SHALL show in the empty note of a kept article a hint about the quoting gesture: "Select a passage then ⇧⌘H to quote it here". The hint MUST disappear as soon as the note contains text.

#### Scenario: Empty note
- **GIVEN** a kept article with no note is displayed with the inspector
- **WHEN** the user looks at the Notes section
- **THEN** it shows "Select a passage then ⇧⌘H to quote it here"

#### Scenario: Filled note
- **WHEN** the user types a character in the empty note
- **THEN** the hint disappears

### Requirement: Cairn color
The system SHALL let the user give a cairn a color among red, orange, yellow, green, blue, purple and gray, or none, from its context menu in the sidebar. A cairn without a color MUST keep the accent color. The cairn symbol in the sidebar and the "kept" mark of an article row MUST take the color of the article's cairn.

#### Scenario: Choose a color
- **GIVEN** a cairn "Work" without a color
- **WHEN** the user chooses Color > Blue in the context menu of "Work"
- **THEN** the symbol of "Work" in the sidebar becomes blue, and so does the "kept" mark of the articles of "Work" in the list

#### Scenario: Two cairns
- **GIVEN** "Work" is blue and "Recipes" is green
- **WHEN** the "All articles" list contains a kept article from each
- **THEN** the mark of one is blue and that of the other green

#### Scenario: Remove the color
- **WHEN** the user chooses Color > No color for "Work"
- **THEN** its symbol and its marks go back to the accent color

#### Scenario: Selected row
- **GIVEN** a kept article in a blue cairn
- **WHEN** its row is selected
- **THEN** its "kept" mark is white, readable on the highlight

#### Scenario: Cairn selected in the sidebar
- **GIVEN** a blue cairn
- **WHEN** the user selects that cairn in the sidebar
- **THEN** its symbol is white, readable on the highlight

#### Scenario: Menu swatches
- **WHEN** the user opens the Color submenu of a cairn
- **THEN** each color is preceded by a swatch of that color

#### Scenario: Moved article
- **GIVEN** an article kept in "Work", blue
- **WHEN** the user moves it to "Recipes", green
- **THEN** its mark becomes green

#### Scenario: Other Mac
- **WHEN** the user colors a cairn on a Mac synced through iCloud
- **THEN** the cairn takes the same color on the other Mac
