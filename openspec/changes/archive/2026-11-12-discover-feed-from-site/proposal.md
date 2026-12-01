# Proposal

## Why

To subscribe, you currently need to know the exact URL of the feed (`…/feed.xml`, `…/rss`…), which most sites do not display. You generally know the site's address, not its feed's. Cairn must find the feed on its own from the site's address.

## What Changes

- The "Add Subscription" field accepts the address of a site (or a page) as well as that of a feed.
- If the address is not a feed, Cairn looks for the feeds declared by the page (`<link rel="alternate">` tags for RSS, Atom or JSON Feed), then, failing that, a few usual locations of the site (`/feed`, `/rss`, `/atom.xml`…).
- A single feed found: the subscription is created directly. Several: the user chooses from a list (title and address of each feed). None: a message says so.
- An address entered without `https://` ("example.com") is completed.
- Mac, iPhone and iPad.

## Capabilities

### New Capabilities

_None._

### Modified Capabilities

- `feed-subscriptions`: adding by URL accepts a site address and discovers its feed, with a choice among several feeds.

## Impact

- CairnCore: `Library.addFeed` (normalization, discovery), new HTML link parser shared with `FeedIcon.declaredIcons`, `CairnError` (no feed found).
- App: `AppState.addFeed` and the choice confirmation among several feeds in `ContentView`.
- No new dependency, no data change.
