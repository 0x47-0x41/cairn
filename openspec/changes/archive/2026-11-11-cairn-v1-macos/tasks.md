# Tasks

## 1. Tooling and skeleton

- [x] 1.1 Install Xcode (user action) then `sudo xcode-select -s /Applications/Xcode.app`; check that `xcodebuild -version` responds
- [x] 1.2 Install XcodeGen (`brew install xcodegen`); check that `xcodegen --version` responds
- [x] 1.3 Create the local `CairnCore` package (macOS 27, FeedKit dependency, Swift Testing test target); check that `swift build` then `swift test` pass in `CairnCore/`
- [x] 1.4 Write `project.yml` (`Cairn` app target, macOS 27, Swift 6, dependency on the local package, App Sandbox + network client and user-selected files entitlements), an empty SwiftUI `App` with a `ModelContainer`, and ignore `*.xcodeproj` in `.gitignore`; check that `xcodegen && xcodebuild -scheme Cairn build` succeeds and that the app opens
- [x] 1.5 Complete the README (Xcode/XcodeGen prerequisites, `xcodegen`, `swift test`, build); check that the documented commands work as is

## 2. Data model

- [x] 2.1 Define the SwiftData models `Feed`, `Article`, `Tag` in `CairnCore` per the design (no `.unique`, optional relationships, duplicated `sourceTitle`, normalized `Tag.key`); check with a test that an in-memory `ModelContainer` initializes and that an insert/read round trip works
- [x] 2.2 Implement subscription deletion (deletes its unkept articles, detaches the kept ones); check with a test that the kept article survives with its `sourceTitle`

## 3. Feed fetching

- [x] 3.1 Implement `Data -> ParsedFeed` parsing via FeedKit (title, items with externalID = guid/id otherwise link, link, date, content otherwise summary); check with RSS 2.0, Atom and JSON Feed fixtures, including an item without a date and an item without a guid
- [x] 3.2 Implement `FeedFetcher` (URLSession, TaskGroup limited to 6, result or error per feed); check with a test using a fake `URLProtocol` that a failing feed does not prevent the others
- [x] 3.3 Implement ingestion (deduplication per feed + externalID, fetch date if no date, retention filter, `lastError` set or cleared); check with tests that two identical ingestions create no duplicates and preserve read/kept/note/tags, and that an item older than 30 days is ignored
- [x] 3.4 Implement adding a subscription by URL (fetch + parse before saving, feed title, refusal of a duplicate URL); check with tests the valid, invalid and duplicate cases

## 4. OPML

- [x] 4.1 Implement the OPML parser (`XMLParser`, nested outlines flattened, only those with `xmlUrl`, error if the file is invalid); check with fixtures with and without folders, and an invalid fixture
- [x] 4.2 Implement import (creation of missing subscriptions, added/skipped counts) and the OPML 2.0 generator; check with an export-then-reimport test into an empty database that recreates the same subscriptions, and that a reimport adds nothing

## 5. Retention and search

- [x] 5.1 Implement `Retention` (30 days) and the purge of unkept articles; check with a test that an old unkept article is deleted and that an old kept article is preserved
- [x] 5.2 Implement keep / unkeep (`keptAt`), tags (creation or reuse by `key`, case-insensitive) and in-memory search (title, content, note, tags, `localizedStandardContains`); check with tests: "Swift"/"swift" = a single tag, a search that only finds in the note, and "deploiement" that finds "Déploiement"

## 6. Interface

- [x] 6.1 Build the `NavigationSplitView`: sidebar (All articles, Cairn + tags, subscriptions with unread counts and error indicator), sorted article list with an Unread filter; check by hand with two real subscriptions
- [x] 6.2 Build the reading pane (SwiftUI `WebView` without JS, CSP from the design, links opened in the browser, empty state "No content"), marking as read on display, "Mark as unread", "Mark all as read", "Open in browser" button; check by hand that a link in the content opens the browser and that a `<script>` from the feed does not run
- [x] 6.3 Add the menu commands: Add a feed (sheet with URL input and errors), Import / Export OPML (`fileImporter`/`fileExporter`), Refresh ⌘R with indicator and protection against double triggering; check each command by hand
- [x] 6.4 Wire up launch: purge then refresh in a non-blocking task; check by hand that the interface stays usable during the refresh
- [x] 6.5 Build the Cairn view: list sorted by `keptAt`, filter by tag, `.searchable`, auto-saved note editor, tag input with suggestions, confirmation before removing an annotated article; check by hand a note that persists after relaunch
- [x] 6.6 Allow deleting an orphan article (context menu and Delete key, with confirmation); check with a test that an article from a followed subscription is not deleted and that an orphan is

## 7. Overall verification

- [x] 7.1 Full walkthrough on an empty database: import a real OPML (NetNewsWire or Feedly), ⌘R, read an article, keep it with a note and tag, find it through search, delete its subscription, relaunch the app; check that the kept article, its note and its tag are still there
- [x] 7.2 Run `swift test` in `CairnCore/` and `xcodebuild -scheme Cairn build`; check that both pass with no concurrency warning

## Workflow follow-up

- Archive the change once V1 is validated (`/opsx:archive`).
