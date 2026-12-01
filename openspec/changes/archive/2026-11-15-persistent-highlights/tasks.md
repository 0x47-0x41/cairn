# Tasks

## 1. Note quotes

- [x] 1.1 `Library.quotes(in:)` in CairnCore: one passage per block of consecutive `>` lines, lines joined by a space, text outside quotes ignored; tests in `QuoteTests` (empty note, two blocks, `>` without a space, round trip with `appendQuote`), `swift test` green

## 2. Highlighting in the reader

- [x] 2.1 `HTMLView`: `quotes` parameter, `quoteScript` in `.defaultClient` (text folded across nodes, one `data-cairn-quote` mark per node crossed, first occurrence, cleanup of old marks), run after loading and when `quotes` changes; own color in light and dark; check in Cairn Dev that a passage with a link spanning two paragraphs is highlighted in full
- [x] 2.2 `ArticleDetailView` passes `Library.quotes(in: article.note)`; check in Cairn Dev: highlighted right after ⇧⌘H, still there on reopening, removed when the quote is erased from the note, intact after a search is cleared

## 3. Finding the feature

- [x] 3.1 "Highlight" button (`highlighter` symbol, `.help`) in the reading group of `ArticleDetailView`, via `QuoteButtons` (cairn menu for an unkept article with several cairns); grayed-out version in `DisabledReadingButtons`; check in Cairn Dev that the toolbar layout does not change between one article, several and none
- [x] 3.2 Hint "Select a passage then ⇧⌘H to quote it here" on the empty note of `KeptEditor`, without blocking typing; check that it disappears on the first keystroke

## 4. Verification

- [x] 4.1 Spec scenarios in Cairn Dev (including quote not found and toolbar without an article); `swift test` green and `BUILD SUCCEEDED`
