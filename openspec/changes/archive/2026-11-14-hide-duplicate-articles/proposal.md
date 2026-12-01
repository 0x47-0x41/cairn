# Proposal

## Why

The same article often arrives through several subscriptions (an aggregator and the original blog, a global feed and a category feed). It then appears twice in "All articles", counts twice in the unread and has to be read twice.

## What Changes

- An article whose (normalized) link is already known through another subscription is recorded as **already read** at refresh: reading the original counts as reading its copies, and the counters count it only once.
- The lists that mix several subscriptions ("All articles", "Today", a folder, several selected subscriptions) show only one row per link. A subscription's view and the cairn views always show all their articles.
- The daily digest summarizes and lists each link only once.

## Capabilities

### New Capabilities

### Modified Capabilities
- `feed-fetching`: a received article whose link is already known through another subscription is created as read.
- `article-reading`: a single row per link in multi-subscription lists.
- `daily-digest`: a single copy of each link in the digest.

## Impact

- `CairnCore/Library.swift`: `ingest`, link normalization, duplicate filter, `digestArticles`.
- `App/ContentView.swift`: `visibleArticles` applies the filter to multi-subscription views.
- `CairnCore/Tests/CairnCoreTests/LibraryTests.swift`, `DigestTests.swift`: new tests.
- No SwiftData schema change.
