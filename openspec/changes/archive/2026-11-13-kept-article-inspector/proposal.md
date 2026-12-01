# Proposal

## Why

The bottom pane that carries the note and tags of a kept article is unrefined: it takes the full width while the text is centered, takes about 200 points of height even when empty, and its fields are hand-made grey rectangles. macOS has a standard pattern for "an item's info next to its content": the inspector on the right (Notes, Finder, Keynote).

## What Changes

- The bottom pane disappears. An article's note and tags are in an inspector to the right of the reading pane, as a native grouped form.
- A reading pane toolbar button and the standard View menu shortcut open and close the inspector; its state is remembered.
- The inspector shows the article's cairn (editable when there are several), the date it was kept, the "Notes" (plural label) and the tags.
- Tags are capsules in neutral system colors, with the existing add field and suggestions.
- For an unkept article, the inspector invites the user to keep it.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `cairn`: new article inspector, which carries the note and tags.
- `article-reading`: the reading pane toolbar gains the inspector button, disabled when the pane does not display an article.

## Impact

- `App/ArticleDetailView.swift`: `KeptEditor` becomes the content of the inspector; the bottom pane is removed; button in `ReaderToolbar`.
- `App/CairnApp.swift`: standard inspector commands in the View menu.
- No data or CairnCore touched.
