# Design

## Context

- `Library.addFeed(urlString:)` requires an http(s) URL with a host. It checks that it is not already followed, downloads it with `FeedFetcher.fetch` (which parses directly), then creates the `Feed`.
- `FeedIcon.declaredIcons(inHTML:baseURL:)` already parses the `<link>` tags of the `<head>` with regular expressions, with an `attribute(_:in:)` helper.
- `FeedParser.parse` reads RSS, RDF, Atom and JSON Feed, and throws an error on HTML.

## Goals / Non-Goals

**Goals:**
- A single download of the entered page: first try to parse it as a feed, then read it as HTML.
- Discovery logic entirely in CairnCore, testable without a network.

**Non-Goals:**
- Searching the page body for "RSS" links that are not declared in the `<head>`.
- Suggesting feeds from other sites (aggregators, feed-finding services).

## Decisions

1. **`Library.discoverFeeds(urlString:fetcher:) async throws -> [DiscoveredFeed]`** (`url`, `title`), separate from subscribing:
   1. Normalize the address: without a scheme, add `https://`.
   2. Download once. If the content parses as a feed, return `[that feed]`.
   3. Otherwise, read the `<link rel="alternate" type="application/rss+xml|atom+xml|feed+json">` of the `<head>` (not `application/json` alone: WordPress declares its REST API that way), resolved against the final URL (after redirects). Duplicates are removed and the document order is kept.
   4. If there are none, try the usual paths at the site's origin, in order, and keep those that parse. Stop at the first one found to avoid multiplying requests.
   5. If nothing is found, throw `CairnError.noFeedFound`.

   **Alternative rejected:** do everything in `addFeed`. The choice among several feeds forces a return to the interface between discovery and subscription.
2. **`addFeed` takes the URL of an already discovered feed.** It keeps its checks: duplicate before and after the download, and feed title. `AppState.addFeed(_:)` first calls `discoverFeeds`. With a single result, it adds the feed. With several, it publishes `state.feedChoices` and the interface shows a `confirmationDialog`: one button per feed, with title and address. Feeds already followed are disabled and marked "already followed".
3. **`<link>` parsing shared.** A small utility `HTMLHead.links(in:baseURL:)` is extracted from `FeedIcon`, returning `rel`, `type`, `href`, `title` and `sizes`. `declaredIcons` and feed discovery build on it. We keep the regular-expression shortcut, with the same "shortcut" mention.
4. **The title displayed for a choice** is the `title` attribute of the `<link>`. Failing that, it is the feed's address. We do not download each candidate just to read its title.

## Risks / Trade-offs

- **[Risk]** Some sites declare their feed only via JavaScript. → The usual paths cover part of these cases. Otherwise, the "no feed found" message invites entering the feed's URL.
- **[Risk]** Trying up to 6 usual paths slows adding on a site without a feed. → The requests go out in parallel (limit of 3), with a 10 s timeout.
- **[Trade-off]** The `confirmationDialog` handles very long addresses poorly. The title comes first and the address is truncated in the middle.
