# Tasks

## 1. Logic in CairnCore

- [x] 1.1 Add `SearchToken` (source, tag, unread, kept) and `Library.filter(_:tokens:)` (OR within a type, AND between types); verify with tests: one source, two sources, tag insensitive to case and accents across two cairns, "Kept", tag + unread combination, no tokens (`swift test --only-use-versions-from-resolved-file`)
- [x] 1.2 Add `Library.suggestedTokens(for:in:)`; verify with tests: empty text gives no suggestion, "kor" suggests the source, `source:` and `tag:` prefixes, fixed tokens, tokens already present excluded, limit of 10

## 2. Search field

- [x] 2.1 In `ContentView`, switch the article list to `.searchable(text:tokens:suggestedTokens:…)` with the label of each token, apply `Library.filter` in `visibleArticles`, and clear the tokens when the entry or the subscription selection changes; verify that the build passes
- [x] 2.2 Verify in Cairn Dev with `cairn-run`: "kor" suggests Korben and choosing it creates the token, two sources widen, "Unread" + text narrows, changing entry clears the field, the "Daily digests" view suggests no tokens
