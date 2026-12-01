# Design

## Context

The article list is computed in `ContentView.visibleArticles`: articles of the chosen entry, then `Library.search(searchText, in:)` (text on title, content, note, tags), then the "Unread" filter of the list button. The field is a `.searchable(text:placement: .toolbar)`, cleared when the entry changes. The daily digests view has its own `.searchable`. See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- Native tokens, filtering logic testable in CairnCore, no new persisted data.

**Non-Goals:**
- Tokens remembered between launches or per entry, saved searches.

## Decisions

- **Native API**: `.searchable(text:tokens:placement:prompt:token:)` for the tokens, and `.searchSuggestions { … .searchCompletion(token) }` to suggest them. SwiftUI turns the chosen suggestion into a token and removes the typed text. Observed in Cairn Dev: the `suggestedTokens:` variant, supposed to generate the suggestions, shows none for a field placed in the toolbar on macOS; `searchSuggestions` shows them. Alternative rejected: parsing the text (`source:x`) by hand, which gives a less readable field and parsing edge cases (spaces, quotes).
- **`SearchToken` type in CairnCore**: `enum { source(feedID), tag(key), unread, kept }`, `Identifiable`, with the displayed label (feed title, tag name) carried by the token itself. The source is recognized by the feed's persistent identifier, not by its title, so that two feeds with the same name stay distinct; an article whose subscription was deleted matches no source token. The tag carries its `key` (insensitive to case and accents, like `Library.tagKey`), which groups the same tag across several cairns.
- **Pure filtering**: `Library.filter(_ articles:, tokens:)` groups the tokens by type, OR within a type, AND between types. Applied in `visibleArticles` before `Library.search`, so the text search, the "Unread" button and the highlighting stay unchanged. The "Unread" token and the button stack (neither drives the other): simpler, and the result is the same.
- **Pure suggestions**: `Library.suggestedTokens(for text:, in articles:)` computed on the entry's list before tokens and text. `source:` or `tag:` prefix: only that type, filtered by the rest of the text. Otherwise: sources and tags whose name contains the text (case and accents ignored), plus "Unread" and "Kept" if they match; empty text: no suggestion (the field stays discreet). Tokens already present excluded, list limited to 10.
- **Field per view**: only the article list receives the tokens; `DigestListView` keeps its `.searchable(text:)`. The tokens are a `@State` of `ContentView`, cleared in the same `onChange`s as `searchText`.

## Risks / Trade-offs

- [Subscription renamed or deleted during the search] → the token keeps the title it had and, if the feed is gone, matches nothing, like a search with no results; it disappears when the entry changes.
- [Cost of computing suggestions on every keystroke] → linear scan of the articles already in memory, like `Library.search`; same accepted shortcut.
- [Exact keyboard behavior in the suggestions on macOS (Tab, arrows)] → left to SwiftUI; verified in Cairn Dev.
