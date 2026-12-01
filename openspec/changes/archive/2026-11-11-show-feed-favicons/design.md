# Design

## Context

- `FeedParser` currently reads only the feed title and its items; yet FeedKit exposes the useful fields: Atom `icon`, JSON Feed `favicon`, `icon` and `home_page_url`, RSS/RDF `channel.link` (site link). Atom has no direct site link: the feed's `alternate` link stands in for it.
- `FeedFetcher` downloads and parses feeds in parallel (6 at a time); `Library.refreshAll` applies the results on the main context. Articles are ingested and never modified afterwards.
- The SwiftData schema must stay CloudKit-compatible: optional properties or properties with a default value, no `.unique`.
- The app is sandboxed with `network.client`: requests to sites are already allowed.
- An article keeps `sourceTitle` to survive the deletion of its subscription (`Library.delete(_ feed:)` deletes the unkept ones and lets `nullify` detach the kept ones).

## Goals / Non-Goals

**Goals:**
- An icon lookup testable without network, with the existing `StubProtocol`.
- No icon request on the critical path of displaying articles.

**Non-Goals:**
- Icon per article (only the source matters).
- Visual feedback during the lookup (the generic icon stands in for it).
- Setting for the recheck frequency.

## Decisions

### Lookup order: feed, home page, conventional locations
1. **Feed**: Atom `icon`, JSON Feed `icon` then `favicon` (`icon` is 512 px according to the JSON Feed specification, `favicon` 64 px). RSS `<image>` and Atom `logo` are deliberately ignored: they are often wide, rectangular logos, unreadable at 16 pt.
2. **Home page**: site URL = the feed's site link (RSS `channel.link`, Atom `alternate`, JSON `home_page_url`), otherwise the origin of the feed URL. There we look for the first `<link rel>` containing the token `icon` (`icon`, `shortcut icon`, `apple-touch-icon`) and resolve its `href` against the final URL of the page (after redirects).
3. **Conventional**: `/apple-touch-icon.png`, then `/favicon.ico`, at the origin of the site.

The icons declared by the page are tried from best to worst: `apple-touch-icon` first (usually 180 px, opaque, designed to be cut into a rounded shape), then by the `sizes` attribute, largest first (`any`, vector, before any size; without `sizes`, last); on a tie, document order. A 16 px favicon enlarged in the list circle (about 58 px) is blurry: resolution matters more than declaration order.

Each candidate is kept only if the data decodes as an image (`NSImage(data:)`, which reads PNG, ICO, GIF, JPEG and SVG). Otherwise we move on to the next one. It must also be visible: at least one pixel half opaque once reduced to 64 px. Some sites serve a nearly transparent "ghost" icon, invisible on any background.

- Rejected alternative: a third-party favicon service (Google, DuckDuckGo). Simpler and more reliable, but it reveals the list of subscriptions to a third party.
- Rejected alternative: `/favicon.ico` only. Many recent sites serve their icon only at the path declared in their HTML.

### HTML reading by bounded regular expression
There is no HTML parser in the project, and adding one for a single tag is not worth a dependency. We read at most the first 256 KB of the page, stop at `</head>` and extract the `<link …>` tags by regular expression, case-insensitive and independent of attribute order.
- `shortcut: no real HTML parser, malformed <link> tags or ones generated in JavaScript are ignored; switch to a parser if common sites fail.` This comment will go in the code.

### Storage: icon data on the `Feed`, in external storage
- `Feed.iconData: Data?` with `@Attribute(.externalStorage)` (CloudKit-compatible, kept out of the SQLite row).
- `Feed.iconCheckedAt: Date?`: date of the last lookup, successful or not.
- `Article.sourceIconData: Data?` (external storage): filled only by `Library.delete(_ feed:)` on kept articles, just before deleting the subscription. No copy at ingestion: it would duplicate the icon on every article while only orphans need it.
- Display reads `article.feed?.iconData ?? article.sourceIconData`.
- Maximum accepted size: 512 KB. Beyond that, the candidate is ignored (protection against an "icon" that is actually a big file).
- Rejected alternative: a file cache in `Caches/`. The system can purge it at any time, it would have to be resynchronized with the database, and it would not follow a future CloudKit sync.

### Triggering: after the refresh, at most every 7 days
- `Library.refreshIcons(context:fetcher:now:)` selects the subscriptions whose `iconCheckedAt` is nil or more than 7 days old, runs the lookups in parallel (same limit of 6 as feeds) and applies the results on the main context: `iconData` is replaced only by a newly found icon, `iconCheckedAt` is updated in all cases.
- Called at the end of `AppState.refresh()`, once the articles are ingested and saved, and after a subscription is added. The refresh indicator also covers this step. The 7-day rule makes it rare.
- The icon fields declared by the feed are known at parse time: `ParsedFeed` gains `siteURL` and `iconURL`, passed to the lookup to avoid a second download of the feed. Ingestion copies them onto the `Feed` in two `@Transient` properties (`siteURLHint`, `iconURLHint`): in memory only, they do not touch the schema and `refreshIcons` rereads them on the same objects of the main context without changing signature. For subscriptions that are not refreshed successfully in the session (feed in error), the lookup starts from the origin of the feed URL.
  - Rejected alternative: storing these URLs in the database. Two more columns for information that is reread at each refresh.
- A single 7-day interval, whether the lookup succeeded or not: it spaces out retries after a failure and follows icon changes, without two rules to maintain.

### Display: a shared `SourceIcon` view
- A single SwiftUI view in `App` takes `Data?` and displays the resized image (`resizable`, `scaledToFit`), or the generic symbol `dot.radiowaves.up.forward` if the data is missing or unreadable. Both are overlaid on a hidden `circle` symbol, which sets the frame: the icon thus takes the size and baseline a symbol would have in body text, including the sidebar icon size setting.
  - Rejected alternative: `@ScaledMetric`, which does not follow text size on macOS; and a computation from `NSFont`, which would ignore the sidebar setting.
- Since `NSImage(data:)` decoding is costly in a list, the decoded image is cached in memory by data identity (`NSCache`, key = hash of the data). `shortcut: cache without fine-grained eviction; revisit if memory becomes an issue with hundreds of subscriptions.`
- The icon is placed on a `glassEffect(.regular, in: .circle)` circle (Liquid Glass), always with a margin, according to its shape read once at decoding (four corners opaque or not):
  - **full square**: cropped to a circle at 80% of the diameter, like an app icon; the visible glass ring around it keeps a photo from touching the edge;
  - **cut out**, and the generic fallback: centered at 62% of the diameter.
  - Rejected alternatives: filling the whole circle (the photo touches the edge); limiting the enlargement of small logos to 2× and tinting the glass with their color (small logos lost in the circle, and the tint drowned some logos in their own color).
- Locations: subscription row of `SidebarView` and header of `ArticleDetailView`, at text size; on the left of each row of `ArticleListView`, at a fixed diameter.
- Fixed diameter of the list: height of a row whose title takes its two allowed lines (2 `body` lines + 1 `caption` line + the 2 pt spacing), computed once from the system fonts (`NSLayoutManager.defaultLineHeight`). All rows thus have the same circle, and a row with a short title takes that height.
  - Rejected alternative: measuring each row (`GeometryReader`); circles would vary from row to row.

## Risks / Trade-offs

- [Hostile content served as an icon] → Size capped at 512 KB, decoding by `NSImage` only, no execution; SVGs are rendered by AppKit as a static image.
- [Heavy or slow home page] → Reading limited to 256 KB, 20 s timeout as for feeds, silent failure.
- [Icon declared in client-side generated HTML] → Not found; fallback to `/apple-touch-icon.png` and `/favicon.ico`, then generic icon.
- [Additional requests to sites] → At most two to three per subscription every 7 days, to sites already contacted for their feeds.
- [Schema migration] → Optional properties only: automatic lightweight SwiftData migration, no existing data touched.

## Migration Plan

No manual step: the lightweight migration applies at first launch, then the first refresh looks up the icon of all subscriptions (none has an `iconCheckedAt` yet). Rollback: an earlier version cannot open the migrated database; acceptable for a local, undistributed app, otherwise start from an empty database and reimport the OPML.
