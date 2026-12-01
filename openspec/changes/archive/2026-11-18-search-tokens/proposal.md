# Proposal

## Why

The article list search filters only by free text: you cannot say "unread articles from Korben" or "my kept articles tagged swift" without changing view. macOS offers native search tokens (like Mail and the Finder), which make these filters visible and combinable in the search field.

## What Changes

- The search field of the article lists accepts tokens: a source (subscription), a tag, "Unread", "Kept".
- While typing, the field suggests the tokens that match the text (sources and tags present in the displayed list, and the two fixed tokens); the `source:` or `tag:` prefix restricts the suggestions to that type.
- Tokens combine with each other and with the searched text: two tokens of the same type widen (one source or the other), two different types narrow.
- Changing entry in the sidebar clears the tokens like the text.
- The "Daily digests" view keeps text-only search.

## Capabilities

### New Capabilities

### Modified Capabilities
- `article-reading`: addition of a "Filter by search tokens" requirement next to "Search the current list"; the "Entry change" scenario of the latter extends to tokens.

## Impact

- `CairnCore`: a token type and a pure filtering (and suggestions) function, with their tests.
- `App/ContentView.swift`: `.searchable(text:tokens:suggestedTokens:…)` in place of `.searchable(text:)` for the article list, and tokens reset on entry change.
- No dependency added, no data model change.
- Out of scope: date tokens, saved searches (another backlog idea), tokens in the daily digests.
