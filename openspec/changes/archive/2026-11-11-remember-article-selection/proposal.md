# Proposal

## Why

Today, changing the sidebar entry empties the article selection: the reading pane displays "No article selected" and, when coming back to an already-browsed view, you have to find by hand the article where you left off. At launch, the app also opens with nothing displayed.

## What Changes

- When opening a sidebar entry ("All articles", "Cairn", a tag, a subscription) that has no remembered article, the first article of the list is selected and displayed.
- Each entry remembers the last selected article; when coming back to it, this article is selected again.
- If the remembered article is no longer in the list ("Unread only" filter, search, purge, deletion, unsubscription), the first article of the list is selected instead.
- The current entry and the remembered articles are kept from one launch to the next.
- **BREAKING (behavior)**: an article is no longer marked read merely by being displayed. It is when the user chooses it (click, arrow keys). An automatic selection (first article, restoration) displays it without changing its read state.

## Capabilities

### New Capabilities
<!-- None: article selection falls under article reading. -->

### Modified Capabilities
- `article-reading`: addition of a requirement for default selection, remembered per entry; the "Read / unread state" requirement now marks read only on explicit selection by the user.

## Impact

- **Code**: `App/ContentView.swift` (entry and article selection, per-entry memory, persistence); `App/ArticleDetailView.swift` (read marking conditional on the user's choice).
- **Data**: local preferences (UserDefaults) for the current entry and the remembered articles; no change to the SwiftData model or CloudKit sync. The selection stays specific to each Mac.
- **Dependencies**: no new ones.
