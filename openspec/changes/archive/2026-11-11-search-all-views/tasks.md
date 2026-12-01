# Tasks

## 1. Search in all views

- [x] 1.1 In `App/ContentView.swift`, apply `.searchable` (and `.searchFocused`) to the list in all views instead of only the cairn views; filter `visibleArticles` with `Library.search(searchText, in:)` for "All articles" and subscriptions as for Cairn and tags, before the "Unread" filter; rename the prompt to "Search"; check that `xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build` succeeds
- [x] 1.2 Make ⌘F a simple focus of the current view's field (remove the switch to `.cairn` in `onChange(of: state.isSearchRequested)`) and rename the command in `App/CairnApp.swift` to "Search"; update the `shortcut:` comment of `Library.search` (search now covers all articles, not only the cairn); check that `swift test` passes in `CairnCore/` and that the build succeeds
- [x] 1.3 Check in the app: in "All articles", a search for a word in a title keeps only the matching articles (compare with the expected count in the database); same in a subscription; an accent-free search finds an accented title; with the "Unread" filter active, only the matching unread articles remain; ⌘F from a subscription puts the cursor in its field without changing view; changing entry empties the field; in Cairn, search still finds an article by its note
