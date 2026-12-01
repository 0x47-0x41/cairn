# Design

## Context

See proposal.md - Why. Today, a kept article is recognized by `Article.isKept` (with `keptAt`), used by the purge, the lists and the sidebar. `SidebarItem` has a single `.cairn` case and a `.tag(String)` case (tag key); `SelectionMemory` is indexed by `SidebarItem` and saved as JSON in UserDefaults. Subscription folders already introduced a uniquely keyed named model (`Folder`), a name input alert and the workaround for the neighboring selection on deletion. The schema must stay CloudKit-compatible.

## Goals / Non-Goals

**Goals:** several named cairns, one cairn per kept article, move between cairns, view and tags per cairn, lossless takeover of already kept articles.

**Non-Goals:** grouped "all cairns" view; manual ordering of cairns (sorted by name); icon or color per cairn; unread counter on cairns (there is none today).

## Decisions

- **Model.** New `@Model Cairn { name, key, articles: [Article]? }` with `@Relationship(deleteRule: .nullify, inverse: \Article.cairn)`, and `Article.cairn: Cairn?`. `isKept` is kept: the purge and the lists use it, and changing it would break compatibility with a synchronized database. `Library` maintains the invariant `isKept == (cairn != nil)`. Alternative: derive `isKept` from `cairn` — rejected, a predicate on an optional relationship is less safe in `#Predicate` and the purge depends on it.
- **`Library` API.** `keep(_:in:now:)` (puts it in the cairn and timestamps `keptAt`; for an already kept article, it is a move that keeps `keptAt`, the note and the tags), `unkeep(_:)` (replaces `setKept(false, _)` and also clears `cairn`), `createCairn(named:)`, `rename(_ cairn:, to:)`, `delete(_ cairn:)` (throws `CairnError.lastCairn` if it is the last one; otherwise removes its articles via `setKept(false)` then deletes it), `ensureCairn(context:)` (creates "Cairn" if there is none, puts any kept article without a cairn in the first one by name). The name check (empty, duplicate by key) is shared between folders and cairns: it compares keys in memory, there are few folders and cairns.
- **Launch.** `AppState.launch` calls `ensureCairn` before the purge, then saves. This covers the update of an existing database and kept articles that arrived through synchronization without a cairn.
- **Selection.** `SidebarItem.cairn(PersistentIdentifier)` and `.tag(PersistentIdentifier, String)` (cairn, tag key). The old saved memory no longer decodes: `SelectionMemory.load()` then falls back to its default values ("All articles"), once. The `onAppear` canonicalization handles the new identifiers and brings a vanished cairn or tag back to `.all`.
- **Sidebar.** A "Cairns" section between "All articles" and "Subscriptions", with a "+" ("New cairn…") aligned like the subscriptions one. Each cairn (cairn icon, name) is followed by its indented tags, as today. Cairn context menu: "Rename…", "Delete cairn…" (disabled if it is the last one), with a confirmation stating the article count. The name input alert is generalized to folders and cairns.
- **Keep.** `KeepButton` receives the list of cairns. A single cairn: current behavior (toggle button). Several cairns: a `Menu` listing the cairns, the current cairn checked (choosing another cairn moves the article), then "Remove from cairn" if the article is kept. The same content is used in the context menu under "Keep in cairn". The removal keeps its confirmation when there is a note or tags.

## Risks / Trade-offs

- [Update of an existing database] → `ensureCairn` is idempotent and only files things; verified by launching the app on the current database: all kept articles, their notes and their tags are in "Cairn".
- [Two devices each create the "Cairn" cairn before syncing] → two cairns with the same name may appear; accepted, the user renames or deletes one (same trade-off as folders and tags).
- [The remembered selection is lost once on update] → accepted: the app opens on "All articles".

## Migration Plan

Additions with default values, handled by SwiftData's lightweight migration; `ensureCairn` files the already kept articles at first launch. No rollback to an earlier version on the same database, as for previous schema changes.
