# Tasks

## 1. Discovery in CairnCore

- [x] 1.1 Extract `HTMLHead.links(in:baseURL:)` from `FeedIcon` and route `declaredIcons` through it; the existing FeedIconTests pass unchanged
- [x] 1.2 Address normalization (adding `https://`); tests: "example.com", "example.com/blog", full URL unchanged, non-http scheme rejected
- [x] 1.3 `Library.discoverFeeds`: direct feed, `alternate` links (RSS, Atom, JSON Feed, relative URLs, duplicates), usual paths, `CairnError.noFeedFound`; tests with `StubProtocol` and HTML pages in `Fixtures/`

## 2. Adding from the app

- [x] 2.1 `AppState.addFeed`: discovery then direct addition of a single feed; message "No feed found on this site"; verify on Mac with a blog that declares its feed
- [x] 2.2 Choice among several feeds (`confirmationDialog`, already followed feeds disabled, cancellation without effect) on Mac and on the iPhone simulator
- [x] 2.3 Update the field's help text ("Address of a site or feed") and the README; verify the rendering

## 3. Verification

- [x] 3.1 Try five real sites (WordPress blog, Ghost, Hugo, news site, site without a feed) and note the result in the PR; `openspec validate discover-feed-from-site --strict` passes

## Workflow follow-up

- Archive the change once the PR is merged, with synchronization of `feed-subscriptions`.
