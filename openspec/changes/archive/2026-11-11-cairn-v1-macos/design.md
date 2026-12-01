# Design

## Context

Empty project (see proposal.md - Why). Constraints that weigh on the approach:

- Apple ecosystem only: macOS first, iOS/iPadOS next → the business code must be shareable.
- iCloud sync is out of V1, but must not be made impossible.
- The dev machine only has the Command Line Tools (Swift 6.4): no Xcode, no `xcodebuild`. A signed, sandboxed, launchable SwiftUI app requires Xcode.
- 100% local data, a single user, modest volume (a few hundred subscriptions, a few thousand kept articles).

## Goals / Non-Goals

**Goals:**

- A UI-free core module, testable from the command line, containing models, parsing, OPML, ingestion, purge and search.
- A thin SwiftUI app that only displays and triggers.
- A data schema compatible with a future CloudKit sync.

**Non-Goals:**

- Storage or network abstraction "for later" (no Repository/Service protocols without a second implementer).
- Indexed search (FTS).
- Distribution (notarization, Mac App Store, automatic updates).

## Decisions

### Structure: `CairnCore` package + XcodeGen project

```
cairn/
  project.yml              # XcodeGen -> Cairn.xcodeproj (not versioned)
  App/                     # SwiftUI app target (views, commands, entitlements)
  CairnCore/               # local Swift package
    Package.swift          # depends on FeedKit
    Sources/CairnCore/     # SwiftData models, FeedFetcher, OPML, Retention, Search
    Tests/CairnCoreTests/  # Swift Testing + RSS/Atom/OPML fixtures
```

- `swift test` in `CairnCore/` covers all the logic; the app only contains views.
- XcodeGen keeps a readable, diffable `project.yml` instead of a `.pbxproj`. Rejected alternatives: hand-made Xcode project (pbxproj unreadable in review); SwiftPM executable alone (no bundle, sandbox or entitlements, so not a real app).
- The package is reusable as is by a future iOS target.

### Persistence: SwiftData, CloudKit-compatible schema

Models (in `CairnCore`):

```
Feed     : url, title, lastError?, articles -> [Article] (relation, delete rule nullify)
Article  : externalID, link, title, publishedAt, content?, isRead, isKept, keptAt?,
           note, sourceTitle, feed? , tags -> [Tag]
Tag      : name (displayed), key (lowercase, no accents), articles -> [Article]
```

- No `@Attribute(.unique)` and no mandatory relationship: CloudKit forbids them. Uniqueness (feed by URL, article by `externalID` within a feed, tag by `key`) is guaranteed in the ingestion code, and it is tested.
- `sourceTitle` is duplicated on the article so that a kept article keeps its source after the subscription is deleted. Deleting a subscription: its unkept articles are explicitly deleted, and the `nullify` relationship detaches the kept articles.
- Rejected alternative: GRDB + SQLite FTS5 (better search, but CloudKit sync would have to be written by hand).

### Fetching: FeedKit + URLSession, parallel fetch, writes on the main context

- `FeedFetcher` downloads each feed with `URLSession` and parses it with FeedKit's `Feed(data:)` (RSS, RDF, Atom, JSON Feed), in a `TaskGroup` limited to 6 simultaneous requests. It returns plain values (`ParsedFeed`, `ParsedItem`) or one error per feed.
- Requests ignore the local HTTP cache (`reloadIgnoringLocalCacheData`): without `Cache-Control`, URLSession applies heuristic freshness and a ⌘R could return a stale copy without contacting the server. Feeds are small, a full re-download is acceptable.
- Ingestion (deduplication, insertion, `lastError`) is a core function applied on the main `ModelContext`. It is simple, testable with an in-memory container, and the volume per refresh (a few hundred items) does not justify a `@ModelActor`.
- Deduplication key: the feed's `guid`/`id`, otherwise the link. Existing articles are never modified, which preserves read/kept/note/tags.
- An `isRefreshing` flag on the app side ignores a ⌘R during a refresh.
- The app explicitly saves the context after every operation that inserts objects (add, refresh, import). A model only gets its final `persistentModelID` on save, and a `List` that memorized the temporary identifier no longer finds the selection. The rest of the changes (read, note, tags) go through autosave.
- The app keeps its `ModelContainer` for its whole lifetime: a `ModelContext` does not retain its container.

### OPML: home-made parser and generator on `XMLParser`

FeedKit does not handle OPML. The format is trivial: we recursively walk the `<outline>` elements carrying an `xmlUrl` (folders are flattened), and we write an OPML 2.0 with `text`, `title`, `type="rss"`, `xmlUrl`. Import and export go through SwiftUI's `fileImporter`/`fileExporter`.

### Reading: feed HTML rendering in a locked-down SwiftUI `WebView`

Feed content is HTML. It is displayed in a SwiftUI `WebView` (WebKit, macOS 26+) driven by a `WebPage` that loads a local HTML string (not the web page), with:

- JavaScript disabled (`defaultNavigationPreferences.allowsContentJavaScript = false`), non-persistent data store;
- a CSP `default-src 'none'; img-src https: data:; style-src 'unsafe-inline'`: only remote images get through;
- every link click cancelled and opened in the default browser (`NSWorkspace.open`) by a `WebPage.NavigationDeciding`.

Rejected alternative: `NSAttributedString(html:)` (slow, on the main thread, poor rendering). This is not the "built-in WebView" excluded from the scope: the original page is never displayed.

### Search: in-memory filtering of kept articles

We load the kept articles and filter in Swift with `localizedStandardContains` (case- and accent-insensitive) on title, content, note and tag names. A `#Predicate` does not traverse the relationship to tags well.
shortcut: linear in-memory search, to be replaced by an index if the cairn exceeds ~10,000 articles or if typing becomes slow.

### Retention: 30 days, single constant

`Retention.days = 30` in the core is used in two places: the purge at launch (unkept articles published before the limit) and the ingestion filter (an article already older than the limit is not imported, otherwise it would reappear at every refresh). No user setting in V1.

### UI: 3-column `NavigationSplitView`

```
+----------------+------------------------+-----------------------------+
| All articles   | [x] Unread             | Title                       |
| Cairn          |                        | Source - date     [Keep]    |
|  - tag swift   | * Article title  date  | --------------------------- |
|  - tag k8s     |   Article title  date  | feed HTML content           |
| ----------     |                        |                             |
| Subscription(3)|                        | Note / Tags (if kept)       |
| Subscription ! |                        | [Open in browser]           |
+----------------+------------------------+-----------------------------+
 File: Add a feed, Import OPML, Export OPML ; View: ⌘R
```

Search goes through `.searchable` on the Cairn view. Commands are in the app menu via `.commands`.

shortcut: the article `List` is rebuilt (`.id(articles.count)`) when articles arrive, because macOS keeps a stale row height (truncated row) for rows inserted while displayed. Cost: return to the top of the list and loss of keyboard focus at every refresh that adds articles. To be removed when SwiftUI fixes the problem. `scrollPosition` (macOS 15) was tried to restore the position: it has no effect on a `List` (only on `ScrollView`).

⌘F (Edit menu) switches to the Cairn view if needed and puts the focus in the search field (`.searchFocused`).

### Sandbox and build settings

- App Sandbox with `com.apple.security.network.client` and `com.apple.security.files.user-selected.read-write` (OPML).
- Targets the latest version of macOS (27.0), Swift 6 in language mode 6, swift-tools 6.4; FeedKit at the floor of its latest version (10.10.2). Dependabot proposes new dependency versions every week; the macOS target is raised by hand with each new major version.

## Risks / Trade-offs

- [Xcode absent from the machine] → Installing Xcode is the first task, and nothing else can be built before it. XcodeGen is installed via Homebrew.
- [Swift 6 strict concurrency and SwiftData: `Sendable` errors between fetch and context] → The fetcher only returns `Sendable` structs, and only the main context touches the models. If blocked, the app target goes back to language mode 5, without touching the design.
- [Malformed or exotic feeds that FeedKit rejects] → Error isolated per feed (feed-fetching spec). A test fixture is added for each real case encountered.
- [OPML variants depending on the reader (Feedly, NetNewsWire, Inoreader)] → The parser only depends on `xmlUrl` and ignores the rest. Fixtures from several readers.
- [No uniqueness constraint in the database] → Deduplication depends on the ingestion code. It is covered by tests of successive refreshes.
- [Linear search] → Acceptable for the targeted volume, see the shortcut above.
- [Hostile HTML content in a feed] → No JS, restrictive CSP, no navigation in the view.

## Migration Plan

None: first version, no existing data.
