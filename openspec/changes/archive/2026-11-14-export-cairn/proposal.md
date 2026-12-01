# Proposal

## Why

What you keep in a cairn (links, notes, tags) stays locked inside Cairn. A Markdown export lets you reread it, share it or pour it into a note-taking tool (Obsidian, Notes, a repository).

## What Changes

- "Export as Markdown…" in the context menu of a cairn: a `.md` file named after the cairn, saved wherever the user wants.
- The file contains the cairn name, then each article (from most recently kept to oldest): title as a link, source, publication and keep dates, tags, note as a quote.
- No article content or AI summary: the export keeps what the user added and the link to the original.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `cairn`: Markdown export of a cairn.

## Impact

- `CairnCore`: `Library.markdown(for:)`, tested.
- `App/SidebarView.swift` (menu and save panel), `App/AppState.swift` (`OPMLDocument` becomes `ExportDocument`, OPML or Markdown).
