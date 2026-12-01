## Context

`Library.ingest` already deduplicates per subscription (`externalID`). Across subscriptions, nothing: the same link gives two `Article`s, two rows, two unreads. The views are filtered in memory in `ContentView.visibleArticles`; the counters (`Feed.unreadCount`, the unread `@Query` of `SidebarView`, the Dock badge) count `isRead`.

## Goals / Non-Goals

**Goals:** one row per link in multi-subscription views; a duplicate does not count as unread; a duplicate does not weigh twice in the digest.

**Non-Goals:** merging the articles in the database; syncing the read state in both directions afterwards; detecting duplicates by title or content; migrating duplicates already in the database (the purge will make them disappear).

## Decisions

- **The duplicate is born read, at ingestion.** Rather than propagating `isRead` to each of the five places that modify it (selection, toolbar, batch, "Mark all as read", sidebar), `ingest` creates as read an article whose normalized link already exists elsewhere. Reading the original is therefore enough, and all the counters stay right without change. Accepted limit: marking the original unread again does not touch the copy.
- **Lookup of known links:** a `Set` of the normalized links of all articles, computed once per refresh in `refreshAll` and passed to `ingest` (parameter with an empty default for existing calls); `ingest` adds each inserted link to it, which covers two feeds bringing the same link in the same refresh.
- **Normalization** (`Library.linkKey(_:) -> String?`, `nil` for an empty or invalid link): via `URLComponents`, scheme ignored, host lowercased without `www.`, path without trailing `/`, fragment removed, `utm_*` parameters removed, other parameters kept in their order.
- **Display:** `Library.withoutDuplicates(_ articles: [Article]) -> [Article]` keeps the input order and, per key, a single copy: kept, otherwise unread, otherwise the first encountered (the most recent, the list being sorted by descending date). Applied in `visibleArticles` to the `.all`, `.today`, `.folder` and multi-subscription cases, before the search and the "Unread" filter. Not to the `.feed`, `.cairn`, `.tag` cases.
- **Digest:** `digestArticles` goes through `withoutDuplicates`.

## Risks / Trade-offs

- [Two different URLs for the same article (AMP, redirects, another tracking parameter)] → not detected; acceptable, to extend in `linkKey` if needed.
- [A significant query parameter identical except for the order] → treated as two links; rare.
- [Computing the `Set` scans all articles at each refresh] → a few thousand articles at most thanks to the purge; negligible.
- [Copy already read in its subscription's view although the user did not open it there] → intended: it is the same article.
