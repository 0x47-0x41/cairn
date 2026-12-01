# Design

## Context

- `ContentView` keeps two `@State`: `selection: SidebarItem?` (entry, `.all` by default) and `selectedArticleID: PersistentIdentifier?`. `onChange(of: selection)` resets `selectedArticleID` to `nil`, hence the empty pane.
- The visible list is computed (`visibleArticles`) from the entry, the "Unread only" filter and the cairn's search. The reading pane resolves the article among **all** articles, not only the visible ones: an article that leaves the list (read with the filter active) stays displayed.
- `ArticleDetailView` marks read via `.task(id: article.persistentModelID) { article.isRead = true }`, so any displayed article becomes read.
- The models are synchronized by CloudKit. The selection must stay specific to the Mac.

## Goals / Non-Goals

**Goals:**
- Distinguish the selection made by the user from the automatic selection, to mark read only the former.
- A single source of truth per entry, persisted without touching the SwiftData model.

**Non-Goals:**
- Restoring the list's scroll position. The `List` is already rebuilt each time articles arrive (`.id(articles.count)`).
- Synchronizing the selection between devices.
- Remembering the state of the "Unread only" filter or the search text.

## Decisions

### Memory: a dictionary per entry in `@AppStorage`
A `Codable` structure containing the current entry (`SidebarItem`) and `[SidebarItem: PersistentIdentifier]`, encoded as JSON in a single UserDefaults key, loaded into a `@State` and rewritten on each change (an `@AppStorage` of `Data` would force decoding on each read in `body`). `SidebarItem` becomes `Codable` by synthesis (`PersistentIdentifier` is `Codable`).
- *Alternative: `@SceneStorage`.* Rejected: scene restoration depends on the macOS "Close windows when quitting an application" setting, which would make persistence random.
- *Alternative: a field on the SwiftData model.* Rejected: this field would be synchronized by CloudKit and would require a migration.
- Identifiers remembered for deleted entries or articles stay in the dictionary. They do no harm, since each read checks that the article exists. They are not cleaned up: the volume is negligible.

### Resolution of the displayed article
The displayed article is the entry's remembered article if it still exists among all articles, otherwise the first of `visibleArticles`.
On each entry change and at launch, if the remembered article is not in `visibleArticles`, the first visible article replaces it in the memory. This replacement counts as an automatic selection. The fallback is thus applied when coming back to an entry, without making the selection jump during reading: with the "Unread only" filter, the article you have just read stays displayed, as today.
- *Alternative: always fall back to the first visible article when the remembered article is hidden.* Rejected: with the "Unread only" filter, reading an article would hide it immediately, which would display and mark read the next one, in a cascade.

### Read only at the user's choice
The binding passed to the articles' `List` is built by hand. Its `set`, which SwiftUI calls only on a user action (mouse or keyboard), writes to the memory and retains the chosen article (`pickedID`). Changing entry clears `pickedID`. `ArticleDetailView` receives `marksRead = (displayed article == pickedID)` and marks the article read in its `.task` only in that case. If the chosen article disappears (purge, deletion), the fallback article does not match `pickedID` and is therefore not marked read.
- *Alternative: a simple boolean raised by the `set`.* Rejected: the boolean would stay raised when the chosen article is deleted, and the fallback article would then be marked read.

### Entry gone at relaunch
At launch, a `.feed` entry absent from the subscriptions or a `.tag` absent from the tags carried by a kept article is replaced with `.all`. This requires a `@Query` of subscriptions in `ContentView`, the sidebar already having its own. At runtime, deleting a subscription already resets to `.all` (`SidebarView`).

## Risks / Trade-offs

- [An automatically selected article then clicked again is not marked read: clicking an already-selected row does not trigger the binding's `set`] → The user can mark it read by moving to another article and coming back, or with "Mark all as read". It is a limited and accepted gap.
- [A `PersistentIdentifier` re-read from JSON is `==` to the in-memory identifier but does not have the same hash: it does not find its key in the dictionary, which creates duplicates and loses the memory after a restart (observed during tests)] → At launch, each re-read identifier is replaced with `context.model(for:).persistentModelID`.
- [A `PersistentIdentifier` can become invalid after a store reset] → The resolution no longer finds it and falls back to the first article.
- [The list is empty at launch, before the first refresh] → The resolution is computed: the first article appears as soon as the articles arrive, without being marked read.

## Migration Plan

No migration: in the absence of the `@AppStorage` key, we start from "All articles" with no memory. To roll back, it is enough to restore the code; the orphan key is ignored.
