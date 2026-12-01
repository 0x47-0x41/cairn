# Proposal

## Why

Keeping up with tech news every day today means juggling tabs, generic RSS readers and scattered notes: you read a lot, keep little, and what you keep is hard to find again. Cairn brings sources together, lets you skim new items quickly and keep only the "stones" worth keeping, annotated and easy to find. The repo is empty: this first version lays down the complete macOS application.

## What Changes

- Creation of a native macOS application (first platform; iOS/iPadOS targeted next).
- Subscription to RSS / Atom feeds (add by URL, remove, list), OPML import and export.
- Feed fetching at launch and on demand, with article deduplication.
- Reading: article list, read / unread state, display of the content provided by the feed, opening the article in the browser.
- Automatic purge of unkept articles after 30 days.
- The "cairn": keep an article, add a personal note and tags to it, find kept articles through full-text search.
- Out of scope for V1: aggregators (HN, Reddit), email newsletters, social networks, WebView or extracted reader mode, background refresh, iCloud sync, AI features, iOS app.

## Capabilities

### New Capabilities

- `feed-subscriptions`: management of RSS/Atom feed subscriptions, including OPML import and export.
- `feed-fetching`: fetching of subscribed feeds, article extraction and deduplication.
- `article-reading`: browsing received articles, read/unread state, opening in the browser and purging of old unkept articles.
- `cairn`: keeping chosen articles with a note, tags and full-text search.

### Modified Capabilities

<!-- None: the project has no spec yet. -->

## Impact

- New code: macOS SwiftUI application and testable core module (no existing code).
- New dependency: FeedKit (RSS/Atom/JSON Feed parsing) via Swift Package Manager.
- Tooling: Xcode is required to build and run the application (absent from the machine to date); XcodeGen to generate the project.
- Data stored locally on the Mac; no remote service.
