# Proposal

## Why

The cairn is unique: professional monitoring and personal reading get mixed in it, and tags are not enough to separate collections that you want to browse in isolation. Several named cairns make it possible to keep distinct collections, each with its own articles and tags.

## What Changes

- The user can create several named cairns ("Pro", "Perso"…), rename and delete them. The current cairn becomes a cairn named "Cairn" that keeps all already kept articles.
- A kept article is in a single cairn. The "Keep" button opens a menu of cairns (with a single cairn, the click keeps directly, as today); right-click offers "Keep in cairn".
- A kept article can move from one cairn to another without losing its note or tags (same menu, current cairn checked).
- In the sidebar, a "Cairns" section lists each cairn, with under it the tags of its own articles; the section's "+" creates a cairn. Each cairn and each tag of a cairn has its own view, with search, filter and remembered selection.
- Deleting a cairn removes its articles from the cairn (note and tags lost), after a confirmation stating their number. The last cairn cannot be deleted.
- Tags remain shared: the same tag can be used in several cairns and suggestions come from all cairns.

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `cairn`: several cairns (creation, renaming, deletion), choice of the cairn when keeping an article, move between cairns, view and tags per cairn.

## Impact

- **Data**: new `Cairn` model (SwiftData, CloudKit-compatible) and optional relationship `Article.cairn`. At launch, if no cairn exists, a "Cairn" cairn is created; any kept article without a cairn is put in it (existing articles, or coming from a device not yet up to date).
- **Code**: `CairnCore` (`Models`, `Library`: keep in a cairn, move, operations on cairns, catch-up at launch, tests); `App/SidebarView.swift` (Cairns section); `App/ContentView.swift` (`SidebarItem` per cairn and per tag of a cairn, list, title, memory); `App/ArticleDetailView.swift` (`KeepButton` as a menu); `App/AppState.swift` (catch-up at launch).
- **Dependencies**: no new ones.
