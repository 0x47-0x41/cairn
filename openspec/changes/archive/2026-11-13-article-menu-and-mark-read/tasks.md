# Tasks

## 1. Sidebar

- [x] 1.1 Add "Mark all as read" to the menus of a subscription and of a folder, and check in the app that the counters drop to zero and that the action is grayed out without unread articles

## 2. Articles

- [x] 2.1 Add "Copy link" / "Copy links" to `ArticleMenuItems` and check the clipboard contents
- [x] 2.2 Add the "Article" menu (`ArticleCommands`, `ArticleSelection`) with ⇧⌘L, ⇧⌘U and ⌘↩, and check that it is enabled with an article displayed, grayed out without a selection, and that ⇧⌘U toggles the displayed article

## 3. Integration

- [x] 3.1 Build the app (`xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build`) and check `BUILD SUCCEEDED`

## Workflow follow-up

- Commit, archive the change while syncing the specs, then merge into `main`.
