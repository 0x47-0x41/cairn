# Proposal

## Why

"Highlight" leaves no trace in the article: when reopening it, you cannot see what you kept, although the word promises a highlight. And the action only exists in the Edit menu (⇧⌘H), where you have to look for it.

## What Changes

- Passages quoted in the note (`> …` blocks) stay highlighted in the article, in a color distinct from the search one. The note remains the only source: erasing or editing a quote removes its highlight, with nothing more stored.
- A "Highlight" button (highlighter) joins the reader toolbar, with the same rule as the menu: direct with one cairn or on a kept article, cairn menu otherwise. It is grayed out without an article, like the other reading buttons.
- An empty note hints at the gesture: "Select a passage then ⇧⌘H to quote it here".
- Replaces the requirement "the passage MUST NOT stay highlighted in the article".

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `cairn`: quoted passages stay highlighted in the article; "Highlight" in the toolbar; hint in the empty note.

## Impact

- `CairnCore/Sources/CairnCore/Library.swift`: extraction of the quotes of a note (pure, tested function).
- `App/HTMLView.swift`: script that highlights the quotes in the page, across text nodes.
- `App/ArticleDetailView.swift`: passes the quotes to the reader, button in `ReaderToolbar` (and its grayed-out version), hint in the note of `KeptEditor`.
- No model change or migration.
