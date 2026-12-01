# Tasks

## 1. Requests

- [x] 1.1 `FeedFetcher(credentials:)` adds the Basic header; 401 error message; test with a protected host

## 2. App

- [x] 2.1 `Credentials` (keychain): read, save, remove per host; wired to the app's `FeedFetcher`
- [x] 2.2 Credentials alert on 401 when adding, then retry
- [x] 2.3 "Credentials…" in a subscription's menu; verify in Cairn Dev with a protected feed

## 3. Integration

- [x] 3.1 `swift test` green and `BUILD SUCCEEDED`
