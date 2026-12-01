# Design

## Context

- `Article.content` contains the HTML provided by the feed. `HTMLView` displays it with WebKit (`WebPage`), without JavaScript; only remote images are loaded, and links open in the browser.
- `Library.isExcerpt` judges that content is an excerpt if it has fewer than 500 characters of text. `articleSummaryPrompt` and `digestPrompt` read `content`.
- `FeedIconFetcher.download` already knows how to download a page over HTTP(S), with a size limit.
- The SwiftData schema is CloudKit-compatible: every property has a default value or is optional.

## Goals / Non-Goals

**Goals:**
- Reliable extraction on most news sites and blogs, without writing a home-grown heuristic.
- The same rendering and the same protections as the feed content.

**Non-Goals:**
- Pages behind a login or paywall: we pass neither cookies nor credentials.
- Multi-page articles, or sites that display their content only through JavaScript.
- Loading the full text of all articles by default: it is opt-in, per subscription.

## Decisions

1. **Extraction with Mozilla's Readability.js, embedded in the app and run in an invisible `WebPage`.**
   - The page is loaded as an HTML string (`load(html:baseURL:)`), with the page's JavaScript disabled (`allowsContentJavaScript = false`). Our script then runs in an isolated world (`callJavaScript(_:contentWorld:)`): `new Readability(document).parse()`. It returns `content` (cleaned HTML), `title` and `length`.
   - **Why:** it is the algorithm of Firefox's Reader mode. It is proven, under the Apache 2.0 license, and WebKit is already used by the app.
   - **Rejected alternative:** a Swift heuristic based on regular expressions (like `FeedIcon.declaredIcons`). It is fragile on real-world HTML.
   - **Rejected alternative:** SwiftSoup, plus a port of Readability. It is one more dependency, and a port to maintain.
2. **Download without cookies.**
   - It goes through an ephemeral `URLSession` (`.ephemeral`, no cookies), with a generic browser `User-Agent`, a 5 MB limit and a 20 s timeout.
   - The resulting HTML is passed to `WebPage`. WebKit therefore makes no navigation request to the site; it only loads images at render time.
3. **The result also goes through `HTMLView`.** The same rules apply: no script, links to the browser. The HTML coming from Readability is stored as is; we do not reinterpret it.
4. **Data model:**
   - `Article.fullContent: String?` and `Article.fullContentFetchedAt: Date?`;
   - `Feed.loadsFullContentSince: Date?`, the date the option was activated (nil when it is disabled), to load only the articles that arrived afterwards;
   - a display state `Article.showsFeedContent: Bool = false`, to go back to the feed content and remember it from one viewing to the next.

   All these properties have a default value. The SwiftData migration is lightweight, and the purge deletes the full text along with the article.
5. **Choice of the content used.**
   - A `Library.readableContent(_:)` function returns the full text if it exists, otherwise the feed content.
   - It is used for display (unless the user chose the feed content), for the article summary prompt, and for the 200-character excerpt of the daily digest.
   - `isExcerpt` remains computed on the content actually summarized.
6. **Automatic loading:**
   - After `refreshAll`, we load the full text of the articles of automatic-mode subscriptions published since activation and never attempted (`fullContentFetchedAt` nil). An attempt, successful or not, sets `fullContentFetchedAt`.
   - At most 3 loads at a time, in a separate task that does not delay the end of the refresh.
   - A failure stays silent, and there is no automatic retry.

## Risks / Trade-offs

- **[Risk]** Readability extracts nothing on client-side rendered pages. → The "no main content" message is shown, and the feed content stays visible.
- **[Risk]** Some sites block clients that are not browsers (403). → We treat it as an ordinary failure, and the user can open the article in the browser.
- **[Risk]** The full text of automatic-mode subscriptions makes the database grow. → It is opt-in, and the 30-day purge already applies to unkept articles.
- **[Trade-off]** The embedded script (~90 KB) has to be updated from time to time. Its version is pinned in the repository, with its license.

## Migration Plan

- New optional properties: automatic migration, no manual step.
- Rollback: the added columns are ignored by a previous version.
