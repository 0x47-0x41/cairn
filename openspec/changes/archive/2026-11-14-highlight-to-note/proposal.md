# Proposal

## Why

What is worth remembering in an article often fits in one sentence. Today you have to copy it then paste it by hand into the inspector's note: remembering a passage should take a single gesture.

## What Changes

- In the reading pane, selecting text then choosing "Highlight" (Edit menu, ⇧⌘H) appends the passage as a Markdown quote (`> passage`) to the end of the article's note.
- An unkept article is kept first: directly when only one cairn exists, in the chosen cairn otherwise ("Highlight in").
- No persistent highlighting in the article: the note is the only trace.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `cairn`: quoting a passage of the article in its note.

## Impact

- `CairnCore/Sources/CairnCore/Library.swift`: appending a quote to a note (pure function, tested).
- `App/HTMLView.swift`: reading the `WebPage` selection.
- `App/CairnApp.swift`: "Highlight" in the Edit menu, ⇧⌘H.
- `App/ArticleDetailView.swift`: links the action to the displayed article and to the cairns.
- Spotlight follows with no change (the note is already indexed).
