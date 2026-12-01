# Design

## Context

See proposal.md for the why. Today "keep" is carried by `Article.isKept`/`keptAt`/`cairn`, the purge (`Library.purge`) spares `isKept`, and the read state is written directly (`article.isRead = …`) in about ten places in the app (selection, menus, "Mark all as read", marking a subscription or a folder as read). The schema must stay CloudKit-compatible: properties with a default value or optional.

## Goals / Non-Goals

**Goals:**
- A queue separate from cairns, which empties itself on reading, without touching the many places that write `isRead`.

**Non-Goals:**
- Automatic expiry of the queue after N days.
- Spotlight indexing and Markdown export of the queue (only kept articles go there).
- Manually reordering the queue.

## Decisions

### A `readLaterAt: Date?` date, membership derived from the read state
`Article.readLaterAt` (nil by default, hence CloudKit-compatible, no migration). An article is **in the queue** when `readLaterAt != nil && !isRead`. Leaving the queue on reading is therefore free: none of the places that write `isRead` has to change, including iCloud sync from another Mac.
- Add: `readLaterAt = now`, `isRead = false`. Remove: `readLaterAt = nil`.
- Accepted consequence (spec "Mark as unread again"): an article read then put back to unread returns to the queue, at its place (the date is kept). This is consistent: "unread" means "still to read".
- Rejected alternative: a boolean cleared each time it goes to read. All writes of `isRead` would have to be intercepted (or a `didSet`, unreliable with `@Model` and sync), for no gain.
- `Library.readLater(_:now:)` and `Library.removeFromReadLater(_:)` like `keep`/`unkeep`, and `Article.isQueued` (computed, `@Transient` unnecessary) for the UI.

### Independent of "keep"
The queue touches neither `isKept`, nor `cairn`, nor note, nor tags. A kept article can also be in the queue; keeping an article of the queue does not remove it from it (the two intents are different: "to read" vs "to keep").

### Purge
The predicate becomes `!$0.isKept && ($0.readLaterAt == nil || $0.isRead) && $0.publishedAt < cutoff`. A read article of the queue becomes purgeable normally again. To verify: SwiftData's `#Predicate` accepts comparing an optional to `nil` (otherwise filter the candidates in memory after the fetch, the list is small).

### View and list
`SidebarItem.readLater`, entry under "Today" (`eyeglasses` icon, like Safari's reading list), counter = number of articles in the queue. List: articles that are `isQueued` **or selected**, sorted by `readLaterAt` descending. Including the selection keeps the row of the article being read until another one is chosen; the "Unread only" filter is not changed.

### Action
A `ReadLaterButton(articles:)` next to `KeepButton` in `ArticleMenuItems` (hence context menu and Article menu, same order) and in the reading pane toolbar. Toggle: "Remove from Read later" if all are in the queue, otherwise "Read later". Shortcut ⇧⌘D (Safari's reading list), free in the app.

### Backup
`ArticleEntry.readLaterAt: Date?` optional: old backups decode (nil) and the restore copies the date back.

## Risks / Trade-offs

- [Article put back to unread by mistake returns to the queue] → intended, and "Remove from Read later" is one shortcut away.
- [`readLaterAt` stays set on read articles] → no visible effect; it is purged with the article. No cleanup.
- [Predicate with an optional rejected by SwiftData at runtime] → purge test in `LibraryTests`; fallback to in-memory filtering.
