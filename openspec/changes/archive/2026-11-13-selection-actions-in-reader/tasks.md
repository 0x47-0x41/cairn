# Tasks

## 1. Selection actions in the reading pane

- [x] 1.1 Give `ArticleSelectionView` an active toolbar (keep, mark read/unread, open in the browser; full article, summarize, share greyed out) with its confirmations, and check by ⌘-clicking three articles that these buttons are active and act on all three
- [x] 1.2 Delete `SelectionActions` and the bar under the list, and check that nothing covers the last row in multiple selection
- [x] 1.3 With two articles without a subscription selected, check that the Delete key and the context menu offer deletion after confirmation

## 2. Integration

- [x] 2.1 Build the app (`xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build`) and check `BUILD SUCCEEDED`

## Workflow follow-up

- Commit the implementation, then archive the change and sync the specs.
