# Tasks

## 1. Persisted selection memory

- [x] 1.1 Make `SidebarItem` `Codable` and replace the `@State` `selection` / `selectedArticleID` of `ContentView` with a `Codable` structure (current entry + `[SidebarItem: PersistentIdentifier]`) stored as JSON in an `@AppStorage` key, falling back to "All articles" with no memory if the key is absent or unreadable; verify that `xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build` succeeds with no concurrency warning
- [x] 1.2 Compute the displayed article (the entry's remembered article if it still exists, otherwise the first of `visibleArticles`), and on entry change as at launch replace in the memory the article absent from `visibleArticles` with the first visible one; remove the reset to `nil` in `onChange(of: selection)`; verify in the app: at launch the first article of "All articles" is displayed, select the 3rd, open "Cairn" then a subscription, come back: the 3rd is selected again; two subscriptions each keep their article
- [x] 1.3 At launch, replace with `.all` a `.feed` entry absent from the subscriptions (`@Query` of subscriptions) or a `.tag` absent from the kept articles' tags; verify in the app: quit on article A of a subscription, relaunch, A is displayed; quit on a subscription, delete it from another session or by editing the key (`defaults write`) to an unknown identifier, relaunch, "All articles" is displayed

## 2. Read only at the user's choice

- [x] 2.1 Pass to the `List` of `ArticleListView` a binding whose `set` writes the memory and raises `marksRead`, programmatic writes lowering it; add `marksRead` to `ArticleDetailView` and make `article.isRead = true` conditional in its `.task`; verify in the app: open a subscription with unread articles, the first is displayed and stays bold with an unchanged counter; clicking the 2nd or moving down to it with the keyboard marks it read
- [x] 2.2 Verify in the app the "Unread only" scenario: filter active, come back to an entry whose remembered article is read, the first unread is displayed and stays unread, no other article changes; clicking an unread article marks it read and it stays displayed

## 3. Integration

- [x] 3.1 Run `swift test` in `CairnCore/` and the `xcodebuild` build; verify that both pass and that `openspec validate remember-article-selection --strict` reports nothing
