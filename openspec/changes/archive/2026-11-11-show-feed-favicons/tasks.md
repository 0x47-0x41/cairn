# Tasks

## 1. Model and feed reading

- [x] 1.1 Add `Feed.iconData` and `Article.sourceIconData` (`@Attribute(.externalStorage)`, optional) and `Feed.iconCheckedAt: Date?`; check that `swift test` still passes, in particular `storeRoundTrip` on an in-memory store
- [x] 1.2 Extend `ParsedFeed` with `siteURL` and `iconURL` filled in by `FeedParser` (RSS/RDF `channel.link`; Atom `icon` and the feed's `alternate` link; JSON Feed `favicon` then `icon`, and `home_page_url`); add `<icon>` to `atom.xml`, `favicon` and `home_page_url` to `feed.json`, and check with `FeedParserTests` the values read for the three formats, including RSS without an icon

## 2. Icon lookup

- [x] 2.1 Implement the extraction of `<link rel=…icon…>` from an HTML page (regular expression bounded at `</head>`, `href` resolved against the page URL, `shortcut:` comment from the design); check with unit tests: `rel="icon"`, `rel="shortcut icon"`, attributes in another order, uppercase, relative and absolute `href`, page without an icon
- [x] 2.2 Implement the icon lookup in `FeedFetcher` (icon declared by the feed, then home page read up to 256 KB at most, then `/favicon.ico`; a candidate is kept only if it is at most 512 KB and decodes with `NSImage(data:)`); add to `StubProtocol` hosts serving a page with `<link rel="icon">`, a lone `/favicon.ico`, an unreadable icon and an oversized icon, and check with a test each branch of the lookup order and the "no icon" case
- [x] 2.3 Implement `Library.refreshIcons(context:fetcher:now:)` (subscriptions never checked or checked more than 7 days ago, 6 in parallel, `iconData` replaced only by a found icon, `iconCheckedAt` always updated); check with tests: an icon is stored, a second run on the same day makes no request, a failure keeps the existing icon, a subscription checked 8 days ago is checked again
- [x] 2.4 Rank the icons declared by the page (`apple-touch-icon`, then decreasing `sizes`), try `/apple-touch-icon.png` before `/favicon.ico`, prefer JSON Feed `icon` over `favicon`, and reject an icon with no pixel at least half opaque; check with tests the order of preference, the fallback to `/apple-touch-icon.png` and the rejection of a nearly transparent icon

## 3. Orphaned kept articles

- [x] 3.1 In `Library.delete(_ feed:)`, copy `feed.iconData` into `sourceIconData` of each kept article before the deletion; extend `deletingFeedKeepsKeptArticles` to check that the kept article keeps the icon after `save()`

## 4. Triggering in the app

- [x] 4.1 Call `Library.refreshIcons` at the end of `AppState.refresh()` (after the articles are saved) and after a subscription is added in `AddFeedSheet`, then save; check by hand that an added subscription shows its icon without ⌘R, and that an immediate ⌘R triggers no new icon request (no access to the home page in the network console or via a breakpoint)

## 5. Display

- [x] 5.1 Create the `SourceIcon` view (icon data or generic symbol `dot.radiowaves.up.forward`, at the size of a symbol in body text thanks to a hidden symbol, `scaledToFit`, in-memory cache of decoded images); check with an `ImageRenderer` rendering that a PNG icon, an ICO icon and missing or unreadable data are displayed at the same size and aligned with the text
- [x] 5.2 Show `SourceIcon` before the subscription name in `SidebarView`, before `sourceTitle` in the `ArticleListView` row and in the `ArticleDetailView` header, reading `article.feed?.iconData ?? article.sourceIconData`; check by hand in the app, with real subscriptions, the three locations, the generic icon of a subscription without an icon and the icon of a kept article whose subscription was deleted
- [x] 5.3 Present the icon in a Liquid Glass circle everywhere, and in the article list on the left of the row, at a fixed diameter equal to the height of a row whose title spans two lines; check in the app, by measuring the screenshot, that all circles in the list have the same diameter and cover the height of a two-line row
- [x] 5.4 Fit the icon to the circle with a systematic margin: full square cropped to a circle at 80% of the diameter, cut-out logo centered at 62%; check in the app, after a new icon lookup, that no icon touches the edge of its circle (Korben, OVH) and that the logos stay centered

## 6. Overall verification

- [x] 6.1 Run `swift test` in `CairnCore/` and build the app with the README commands; check that both pass, then launch the app on the existing database and check that the migration applies without loss (subscriptions, kept articles, notes and tags still present) and that the icons appear after the first refresh

## Workflow follow-up

- Archive the change once validated (`/opsx:archive`).
