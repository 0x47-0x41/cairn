# Tasks

## 1. CairnCore

- [x] 1.1 `Article.readLaterAt: Date?` and `isQueued` in `Models.swift`; `Library.readLater(_:now:)` (sets the date, puts it back to unread) and `Library.removeFromReadLater(_:)`; tests in `LibraryTests`: adding a read article puts it back to unread, reading it takes it out of the queue, putting it back to unread returns it there
- [x] 1.2 Purge: spare the unread articles of the queue; test in `LibraryTests` (old queued article kept, old read article of the queue purged)
- [x] 1.3 `Backup.ArticleEntry.readLaterAt` optional, written and restored; extend `BackupTests.roundTrip` and verify that a backup without the field decodes

## 2. App

- [x] 2.1 `SidebarItem.readLater`: title, list (`isQueued` or selected, sorted by `readLaterAt` descending) in `ContentView.swift`; "Read later" entry with a counter under "Today" in `SidebarView.swift`
- [x] 2.2 `ReadLaterButton` in `ArticleMenuItems` (after Keep, ⇧⌘D) and in the reading pane toolbar; toggles on the selection
- [x] 2.3 Verify in Cairn Dev (`/cairn-run`): adding with ⇧⌘D, counter, reading that leaves the row until the selection changes, leaving the queue, kept article + queued

## 3. Integration

- [x] 3.1 `/cairn-check`: `swift test` green and `BUILD SUCCEEDED`
