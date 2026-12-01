# Tasks

## 1. Core

- [x] 1.1 `Library.linkKey(_:)` and its tests (scheme, `www.`, host case, trailing `/`, fragment, `utm_*`, empty link)
- [x] 1.2 `ingest` receives the known links and creates a duplicate as read; `refreshAll` computes the `Set` once; tests: duplicate from another subscription, duplicates in the same refresh, articles without a link
- [x] 1.3 `Library.withoutDuplicates(_:)` (kept, otherwise unread, otherwise the first) and its tests
- [x] 1.4 `digestArticles` without duplicates; test in `DigestTests`

## 2. App

- [x] 2.1 `ContentView.visibleArticles`: duplicate filter for "All articles", "Today", folder and multi-subscription; verify in Cairn Dev with two subscriptions sharing an article

## 3. Integration

- [x] 3.1 `swift test` green and `BUILD SUCCEEDED`
