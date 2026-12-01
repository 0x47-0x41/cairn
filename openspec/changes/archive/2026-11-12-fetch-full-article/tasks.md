# Tasks

## 1. Extraction in CairnCore

- [x] 1.1 Add `Readability.js` (pinned version of mozilla/readability) and its license as a resource of the CairnCore package, and verify that it is loaded from `Bundle.module`
- [x] 1.2 Implement `ArticleExtractor.extract(from url:)`: ephemeral download without cookies (5 MB limit, 20 s), `WebPage` without page JavaScript, Readability's `callJavaScript` in an isolated world; tests with pages recorded in `Fixtures/` (blog, news site, page with no article → "no content" error)
- [x] 1.3 Add `Article.fullContent`, `fullContentFetchedAt`, `showsFeedContent` and `Feed.loadsFullContentSince`; verify that an existing database opens (simulator database created by the previous schema version, opened by the new one)
- [x] 1.4 `Library.readableContent(_:)`, and use it in `articleSummaryPrompt`, `digestPrompt` and `isExcerpt`; tests in LibraryTests (full text takes priority, fallback to the feed)

## 2. Reading on demand

- [x] 2.1 `AppState.loadFullContent(_:)` with an "in progress" state and a per-article error, modeled on `summarize`; verify that switching articles during loading stores the text on the right article
- [x] 2.2 Reading pane: "Load the full article" action (unavailable without a web link), progress, failure message with "Try again" and "Open in browser", toggle "Show the feed content" / "Show the full article"; verify on Mac and on the iPhone simulator with an excerpt feed
- [x] 2.3 Verify that a page with scripts and iframes is displayed without running them (dedicated fixture displayed in the app)

## 3. Automatic mode per subscription

- [x] 3.1 "Always load full articles" option in a subscription's context menu (checkmark), on Mac and iOS
- [x] 3.2 After `refreshAll`, load the full text of the new articles of the affected subscriptions (3 at a time, separate task); test: a refresh does not wait for the loads and a failure leaves the feed content

## 4. Documentation and verification

- [x] 4.1 README: mention the full article and the fact that the site is contacted (without cookies); verify the rendering
- [x] 4.2 Summarize a full article and verify that the panel no longer mentions an excerpt; `openspec validate fetch-full-article --strict` passes

## Workflow follow-up

- Archive the change once the PR is merged, creating the `full-article` spec and syncing `article-summary`.
