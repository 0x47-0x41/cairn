# Design

## Context

See proposal.md (Why) and the deltas in `specs/`. Current state, as observed in the code:

- `ContentView` holds a single-article selection: `memory.articles[entry]` (remembered per entry and across launches, `SelectionMemory`) and `pickedID` (only the article picked by the user is marked read). `ArticleListView` binds `List(selection:)` to a `PersistentIdentifier?`.
- Actions on an article are in a per-row `.contextMenu` (`ArticleListView`), in the `ArticleDetailView` toolbar (`KeepButton`, "Mark as unread", "Open in browser") and in `onDeleteCommand` (orphans).
- `SidebarView` binds `List(selection:)` to a `SidebarItem?`; each subscription, folder and cairn row has its own `.contextMenu`; a subscription is dragged by `.draggable(feed.url)` to a folder (`dropDestination(for: String.self)`).
- `DigestListView`: `selection: PersistentIdentifier?`, per-row `.contextMenu`, `onDeleteCommand`, `DigestDeleteConfirmation`; the `DigestDetail` pane carries the trash button.
- `Library` already offers the single operations (`keep(_:in:)` which moves an already kept article while keeping its note and tags, `unkeep`, `delete(_ article:)` limited to orphans, `move(_:to:)`, `delete(_ feed:)`).

## Goals / Non-Goals

**Goals:**
- Only standard SwiftUI APIs for selection, menus and drag and drop.
- A single code path per action: the single action becomes the "batch of one item" case.

**Non-Goals:**
- Multi-selection of folders, cairns or tags in the sidebar.
- Undo (⌘Z) of a batch action.
- Remembering a multi-selection.

## Decisions

**Selections as `Set`, memory unchanged.** The three lists switch to `List(selection: Binding<Set<…>>)`, which gives ⌘-click, ⇧-click, ⇧-arrow and "Select All" (⌘A) for free. For articles, the binding is computed as follows: a non-persistent `@State multiArticles` set when it contains several items, otherwise `{displayedArticleID}`. The setter writes `memory.articles[entry]` and `pickedID` only when the set has a single item (read marking unchanged), otherwise it fills `multiArticles`. `multiArticles` is cleared when the entry changes: the memory stays what it was before the multi-selection. `SelectionMemory` does not change format, so no migration. Same principle for digests (`memory.articles[.digests]`).
Rejected alternative: persisting sets in `SelectionMemory`. The spec does not ask for it, and the JSON format would have to be migrated.

**Sidebar: subscriptions only.** `SidebarView` receives a `Binding<Set<SidebarItem>>`. `ContentView` keeps `memory.item` (single entry, persisted) plus a non-persistent `@State multiFeeds: Set<PersistentIdentifier>`. The setter normalizes: if the new set has more than one item and contains anything other than a subscription, only the added item is kept (difference with the old set). This pure rule goes in `CairnCore` (`SelectionRule.restrict(old:new:groupable:)`, generic), tested without UI. With several subscriptions, `visibleArticles` filters on `multiFeeds`, the title becomes "N subscriptions", and there is no article memory for this view.

**Context menus: `contextMenu(forSelectionType:)`.** The per-row `.contextMenu` of the three lists are replaced by the selection variant on the `List`. It receives the selection if the clicked row is part of it, otherwise only the clicked row: this is the behavior required by the spec, with no code on our side. In the sidebar, the same menu handles, depending on the content of the set, a cairn (Rename, Delete), a folder (Rename, Delete) or subscriptions (Move to, Delete N subscriptions).
Risk verified at implementation: a remaining per-row `.contextMenu` would mask the selection variant, hence the complete replacement.

**Batch actions: loops over existing operations.** The app calls the single-item functions of `Library` for each item. No new batch API: `keep(_:in:)` already handles moving a kept article (mixed selection). Label rules are computed on the batch:
- "Mark as read" if at least one article is unread, otherwise "Mark as unread".
- "Remove from cairn" only if all are kept; single confirmation if at least one has a note or tags, with the number concerned.
- "Delete N articles…" only if all are orphans, also for `onDeleteCommand`.
- "Open in browser" opens each link, with confirmation beyond 10.

`KeepButton` and `unkeepConfirmation` go from `Article` to `[Article]`. `DigestDeleteConfirmation` goes from `Digest?` to `[Digest]`; `feedToDelete` becomes `[Feed]`.

**Reading pane for a multi-selection.** A small `SelectionSummary` view (a `ContentUnavailableView` "N articles selected", or "N digests selected") carries the same toolbar as the pane of an article or a digest, applied to the batch. The pane toolbar thus exists in all cases, which prevents the list buttons from moving (a problem already encountered in `DigestDetail`).

**Dragging several subscriptions.** `.draggable(feed.url)` becomes `.draggable(containerItemID: feed.url)` with `.dragContainer(for: String.self) { $0 }` and `.dragContainerSelection(selectedFeedURLs)` on the list. The existing `dropDestination(for: String.self)` already receive an array of URLs: they do not change.

## Risks / Trade-offs

- [`List(selection: Set)` in the sidebar with the folders' `OutlineGroup`/`DisclosureGroup`] → to verify early (task 2.1); fallback: handle subscription ⌘-click through the same normalization, without changing control.
- [Rebuilding the article list through `.id(articles.count)` on refresh] → the selection lives in our states and not in the `List`: it survives, but scrolling returns to the top, as today.
- [Verifying gestures] → simulated clicks do not reach the app in this environment; verification goes through accessibility (⌘A, arrows with ⇧, menus via `AXShowMenu`), and a manual check of ⌘-click by the user.
- [Opening many tabs] → confirmation beyond 10.

## Migration Plan

No migration: no model change nor change to the `SelectionMemory` format.
