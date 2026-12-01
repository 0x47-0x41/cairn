# Proposal

## Why

"Keep" files an article in a cairn forever, with a note and tags. For an article simply spotted ("I'll read it tonight"), that is too much: it clutters the cairn and you have to remember to remove it. Creating a "Read later" cairn does not solve the problem, since the article stays there once read.

## What Changes

- A "Read later" mark, independent of "keep": no cairn, no note, no tags.
- A "Read later" entry in the sidebar, under "Today", with the number of pending articles, which lists the queue from the most recently added to the oldest.
- An article leaves the queue as soon as it is read; the read article stays displayed in the list while it is selected.
- Adding an already read article to the queue puts it back to unread.
- "Read later" / "Remove from Read later" action in the context menu, the Article menu (⇧⌘D, like Safari's reading list) and the reading pane toolbar, on an article or a selection.
- An article in the queue is not purged.
- The backup contains the mark and the restore reinstates it.

## Capabilities

### New Capabilities
- `read-later`: the "Read later" queue: adding, removing, dedicated view, leaving on reading.

### Modified Capabilities
- `article-reading`: the purge spares the articles of the queue; the Article menu gains the "Read later" action and its shortcut.
- `backup`: the backup contains the "Read later" mark.

## Impact

- `CairnCore`: `Models.swift` (`Article.readLaterAt`), `Library.swift` (add/remove, purge), `Backup.swift` (optional field, compatible with old backups), tests.
- `App`: `ContentView.swift` (`SidebarItem.readLater`, filtered list), `SidebarView.swift` (entry and counter), `ArticleDetailView.swift` (button, `ArticleMenuItems`).
- SwiftData/CloudKit schema: one optional attribute, no migration.
