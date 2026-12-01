# Proposal

## Why

Many feeds only provide a short excerpt of each article. You then have to open the browser to read the rest, and AI summaries cover only the excerpt: the panel says so, but the summary remains thin. Fetching the article's page and extracting its main content gives real reading in Cairn and better summaries.

## What Changes

- "Load the full article" action in the reading pane: Cairn downloads the article's page, extracts the main text (without menus, ads or comments) and displays it in place of the excerpt.
- The full text is kept with the article, like the feed content, and can be displayed again without a new download. A command lets you go back to the content provided by the feed.
- Per-subscription option "Always load full articles": the full text of the new articles of that subscription is fetched at refresh.
- Article summaries and the daily digest use the full text when it is available.
- Mac, iPhone and iPad.

## Capabilities

### New Capabilities

- `full-article`: fetching, displaying and keeping the full text of an article from its web page, on demand or automatically per subscription.

### Modified Capabilities

- `article-summary`: an article's summary covers the full text when it is loaded, and the panel mentions the excerpt only when the summary covers the excerpt.

## Impact

- **CairnCore:**
  - `Article` model, with the full text and its fetch date;
  - `Feed` model, with the per-subscription option;
  - `Library`, for the prompts and the refresh;
  - content extraction (new module).
- **App:**
  - `ArticleDetailView`: action, toggle and loading state;
  - subscriptions' context menu in `SidebarView`;
  - `AppState`, for the loading.
- **Embedded resource:** Mozilla's Readability.js (Apache 2.0 license), run by WebKit.
- **Data:** new optional properties. The SwiftData migration is lightweight and automatic, and the schema remains CloudKit-compatible.
- **Privacy:** loading a full article contacts the article's site, like opening it in the browser, but without cookies or running the page's scripts.
