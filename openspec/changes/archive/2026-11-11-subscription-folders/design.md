# Design

## Context

See proposal.md - Why. Today, `Feed` has no grouping; `OPML.parse` returns a flat list of `[OPMLFeed]` and `OPML.export` writes flat outlines. The sidebar lists subscriptions sorted by title in a single `Section`, and `SidebarItem` (`all`, `cairn`, `tag(String)`, `feed(PersistentIdentifier)`) determines the article list and the `SelectionMemory` of each entry. The schema must stay CloudKit-compatible: default value on every property, optional relationships, no `.unique`.

## Goals / Non-Goals

**Goals:** a single level of folders, a folder's view as an article list, OPML round trip with folders.

**Non-Goals:** nested folders; manual order of folders or subscriptions (both stay sorted by name); choosing a folder in the "Add Subscription" window (it is filed afterwards); dragging several subscriptions at once.

## Decisions

- **Model.** New `@Model Folder { name, key, feeds: [Feed]? }` with `@Relationship(deleteRule: .nullify, inverse: \Feed.folder)`, and `Feed.folder: Folder?`. The nullify rule gives "deletion puts the subscriptions back at the root" for free. `key` reuses `Library.tagKey` (case- and accent-insensitive), the same identity rule as tags; uniqueness is thus guaranteed in `Library`, as for tags and subscriptions. Alternative: a `folderName: String` on `Feed` — rejected, because renaming would touch every subscription and an empty folder could not exist.
- **`Library` API.** `createFolder(named:)`, `rename(_:to:)` (both throw `CairnError.duplicateFolder` / refuse an empty name), `move(_ feed:, to: Folder?)`, `delete(_ folder:)`. Tested in `CairnCore`.
- **OPML.** `OPMLFeed` gains `folder: String?`. The parser keeps a stack of open outlines without `xmlUrl`; a feed takes the title of the first (outermost) one, so subfolders are merged into their top-level folder. Folders without feeds are ignored. Export groups feeds under one `<outline text="…">` per folder (sorted by name), feeds without a folder at the root. `importOPML` finds folders by key, creates the missing ones, and only files the newly added subscriptions.
- **Sidebar.** In the Subscriptions `Section`: one `DisclosureGroup` per folder (label = folder name, folder icon, badge = sum of the `unreadCount` of its subscriptions, tag `.folder(id)`, context menu Rename… / Delete folder), then the subscriptions at the root. The subscription row is factored into a single view reused in both places. The header's "+" becomes a `Menu` with "Add Subscription…" (⌘N unchanged) and "New folder…". Name entry, for creation as for renaming, goes through an `.alert` with a `TextField`; a duplicate shows the existing `state.message` alert.
- **Drag and drop.** Subscription rows are `.draggable(feed.url)` (a `String` is already `Transferable`; the URL uniquely identifies a subscription); folder rows receive a `.dropDestination(for: String.self)`, and so does the section header for "No folder". The "Move to" context menu is the keyboard and accessible path, and the fallback if drag and drop in a selectable `List` misbehaves.
- **Folder expansion.** Expanded by default; the keys of collapsed folders are stored in `@AppStorage` (on this Mac, like the selection). On renaming, the collapsed state follows the new key.
- **Article list.** `SidebarItem.folder(PersistentIdentifier)`; `visibleArticles` filters the `articles` where `feed?.folder?.persistentModelID == id`. Title = folder name. `SelectionMemory` is already indexed by `SidebarItem`, so memory works as soon as the `onAppear` canonicalization also handles `.folder` identifiers and brings a vanished folder back to `.all`. When the displayed folder is deleted, the selection goes back to `.all` once the row is removed, because the `List` would otherwise move its selection to the neighboring row.

## Risks / Trade-offs

- [Adding a model and a relationship to an existing database in CloudKit format] → both are additions with default values, handled by SwiftData's lightweight migration; verified by launching the app on the existing database: all subscriptions and articles are still there.
- [Drag and drop in a `List(selection:)` on macOS may conflict with row selection] → verified in the app; "Move to" covers the same need in all cases.
- [Two devices create the same folder name before syncing] → duplicates by key may appear after CloudKit sync; accepted, the user can rename or delete one (same trade-off as for tags).

## Migration Plan

No data migration: existing subscriptions have `folder == nil` and appear at the root. Rollback = revert; an earlier version must not reopen the migrated database, so the update remains one-way, like previous schema changes.
