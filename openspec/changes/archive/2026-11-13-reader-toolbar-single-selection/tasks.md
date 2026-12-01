# Tasks

## 1. Shared reader toolbar

- [x] 1.1 Replace the toolbars of `ArticleDetailView`, `ArticleSelectionView` and `DisabledReaderToolbar` with `ReaderToolbar`, and verify in the app that the three states (one article, three articles checked, no article) have the same buttons in the same place
- [x] 1.2 Verify on a displayed article that "Mark as unread" sets it back to unread, then that the button, now "Mark as read", sets it back to read
- [x] 1.3 In selection mode with a single article checked, choose Share and verify that the share sheet opens with that article; with two articles checked, verify that Share is grayed out

## 2. Integration

- [x] 2.1 Build the app (`xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build`) and verify `BUILD SUCCEEDED`

## Workflow follow-up

- Commit the implementation with the other fixes of the same diff, then archive the change and sync the specs.
