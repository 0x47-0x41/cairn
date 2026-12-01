# Proposal

## Why

Search only exists in the Cairn view and its tags. To find an article that was received but not kept, you have to scan "All articles" or a subscription by eye.

## What Changes

- All sidebar views have a search field: "All articles", each subscription, Cairn and each tag. It filters the current view's list.
- Search covers the title, content, note and tags. It ignores case and accents, like the current cairn search.
- Search combines with the "Unread" filter.
- The searched text is cleared when changing entry in the sidebar, as today.
- **BREAKING (behavior)**: ⌘F puts the cursor in the current view's search field instead of switching to the Cairn view. The menu command "Search in the cairn" becomes "Search". To search in the cairn, open Cairn then ⌘F.

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `article-reading`: addition of a requirement to search the current list, across all views, with the ⌘F shortcut.
- `cairn`: removal of the requirement "Search in the cairn", now covered by the search of `article-reading` (the Cairn view is a list like the others).

## Impact

- **Code**: `App/ContentView.swift` (search field on all lists, ⌘F focus); `App/CairnApp.swift` (label of the ⌘F command). `Library.search` is reused as is.
- **Performance**: search now walks all received articles, not only kept ones. The 30-day purge limits their number; the existing linear scan remains sufficient.
- **Dependencies**: none new.
