# Tasks

## 1. Search excerpt

- [x] 1.1 Add `Library.snippet(for:in:)` in `CairnCore/Sources/CairnCore/Library.swift` (nil if the title contains the term or if the term is empty; otherwise first occurrence in the note, then the tags, then the content reduced to text; ~40 characters before, ~80 after, cut on a space, "…" at the cuts; case- and accent-insensitive matching); add tests in `LibraryTests` (term in the title → nil, in the note, in a tag, in HTML content with a tag and an entity, without accent, cut with "…") and check that `swift test` passes

## 2. Highlighting in the list and the title

- [x] 2.1 Add in the app a function that builds a highlighted `AttributedString` (`Color.yellow.opacity(0.45)` background on each occurrence, same matching); use it for the title of the `ArticleListView` rows, display under the title the highlighted excerpt when `Library.snippet` returns one, and for the title of `ArticleDetailView`; pass `searchText` from `ContentView` to the list and the article; check that the build succeeds

## 3. Content highlighting

- [x] 3.1 In `App/HTMLView.swift`, receive the term, add the `mark` style to the page CSS and, after each load and each change of the term, call a script via `callJavaScript` (arguments, without re-enabling the content's scripts) that removes the old `<mark>` elements, highlights all folded occurrences (case, accents) in the text nodes and scrolls the first one to the center; check that the build succeeds

## 4. Verification

- [x] 4.1 Check in the app with screenshots: a word in the title is highlighted with no excerpt; a word present only in the content gives a highlighted excerpt; "deploiement" highlights "Déploiement"; the displayed article has all its occurrences highlighted and scrolls to the first; clearing the search removes highlights and excerpts; a selected row stays readable
