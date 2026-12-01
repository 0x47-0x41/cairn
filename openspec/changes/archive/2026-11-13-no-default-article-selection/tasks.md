# Tasks

## 1. Article selection

- [x] 1.1 In `App/ContentView.swift`, make `displayedArticleID` return `nil` when the remembered article is not in the entry's list, and update its comment
- [x] 1.2 Make `settleArticle()` clear the remembered article that is no longer visible instead of replacing it with the first one, and update its comment
- [x] 1.3 Check that `xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build` succeeds and that `cd CairnCore && swift test` passes

## 2. Verification in Cairn Dev

- [x] 2.1 Launch "Cairn Dev" and check: a subscription never opened shows no article ("No article selected", grayed-out buttons, motionless toolbar); a chosen article is found again when returning to the entry and after relaunch; a remembered article hidden by the "Unread" filter leaves the pane empty; "Daily digests" still shows the most recent one
