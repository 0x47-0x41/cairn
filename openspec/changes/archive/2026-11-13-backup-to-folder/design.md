# Design

## Context

The SwiftData database (`CairnStore`) contains `Feed`, `Folder`, `Cairn`, `Article`, `Tag` and `Digest`. Settings are `UserDefaults` keys read by `@AppStorage`. The app is sandboxed with `files.user-selected.read-write` and ad hoc signed, with no developer account: no iCloud container. `AppState.launch()` already starts one-minute loops (daily digest, automatic refresh). The OPML import (`Library.importOPML`) serves as the model for recreating subscriptions and folders. See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- A readable and complete backup of what cannot be recovered from the feeds.
- A restore that puts the app back in the backed-up state, tested in `CairnCore`.

**Non-Goals:**
- Synchronization between devices (the schema stays CloudKit-compatible for later, without using it here).
- Backup of daily digests (they can be regenerated) and of the interface state.
- Partial restore or merge (user's choice: replace).
- Encryption of the file: it contains no password or key (the Ollama address is a local URL).

## Decisions

- **Format: versioned `Codable` JSON**, in `CairnCore/Backup.swift`: `Backup { version: 1, createdAt, feeds, folders, cairns, articles, settings }`. Subscriptions are identified by their address, folders and cairns by their name, articles are linked to their subscription by its address and, if kept, to their cairn by its name. Icons (the subscription's `iconData`, the `sourceIconData` of a kept article without a subscription) are `Data`, encoded in base64 by `JSONEncoder`. Settings are a dictionary of JSON values (`Bool`, `Int`, `Double`, `String`) for a closed list of keys. JSON rather than plist or archive: readable, and diffable if needed. A `version` field allows refusing a future format.
- **All articles are backed up**, kept or not (user's choice: get back the read state of each). Fields: `externalID`, `link`, `title`, `publishedAt`, `content`, `isRead`, `isKept`, `keptAt`, `note`, `sourceTitle`, `sourceIconData`, `feedURL`, `cairn` (nil if not kept), `tags`, `summary`, `summaryDate`, `summaryEngine`, `fullContent`, `fullContentFetchedAt`, `showsFeedContent`. `externalID` and the subscription are what avoid the duplicate at the next refresh (deduplication per existing feed). An unkept article older than the retention period is purged at the next launch, as usual.
- **Subscription icon**: `iconData` and `iconCheckedAt` are restored, so as not to depend on a new lookup that may fail (observed).
- **Settings backed up**: `articleTextScale`, `showListIcons`, `showsDockBadge`, `refreshInterval`, `articleSummaryHidden`, `collapsedFolders`, `digestEnabled`, `digestTime`, `digestEngine`, `ollamaURL`, `ollamaModel`, `digestRetentionDays`, `digestNotify`. Excluded: `selectionMemory`, `digestLastAttempt`, and the keys of the backup itself (the folder bookmark is only valid on this Mac). A key absent from the current settings is not written; on restore, a key absent from the file is removed, to return to its default value.
- **`Library.makeBackup(context:settings:)` and `Library.restore(_:context:)`** in `CairnCore`, tested on an in-memory database. The restore deletes all `Article`, `Feed`, `Folder`, `Tag` and `Cairn`, then recreates from the file; `Digest` is not touched. The file is fully decoded and validated before any deletion: an unreadable file changes nothing. After the restore, `ensureCairn` guarantees at least one cairn, then the app saves the context and refreshes.
- **Folder access: app-scoped security bookmark** (`URL.bookmarkData(options: .withSecurityScope)`), stored in `UserDefaults` (`backupFolderBookmark`), with the `com.apple.security.files.bookmarks.app-scope` entitlement. The folder is chosen through `fileImporter` (`allowedContentTypes: [.folder]`). Each write does `startAccessingSecurityScopedResource` / `stop…`. A stale bookmark is recreated when possible; if unreadable, the error is shown and the folder must be chosen again.
- **Writing**: `Data.write(to:options: .atomic)` to `Cairn <yyyy-MM-dd HHmm>.json`. The name carries the date, which sorts and identifies Cairn's backups. After a successful write, the files in the folder of the form `Cairn ….json` beyond the 7 most recent (by name) are deleted; other files are not looked at.
- **Scheduling**: key `backupLastDate`, updated after a successful write. Checked at launch, after the first refresh, then in a one-minute loop, like the digest: `folder chosen && (no last date || now ≥ last + 24 h)`. A failure does not advance the date: it would be retried the next minute, which would spam the error; so a failure also records `backupLastAttempt` and the loop waits an hour before retrying.
- **Settings**: "Backup" section with `LabeledContent("Folder")` (name of the folder or "No folder") and a "Choose…" button, the date of the last backup or the error in the section footer, "Back up now" (disabled without a folder) and "Restore…". The restore goes through a `fileImporter` then a destructive `confirmationDialog` ("Restore the backup of …? Your current subscriptions, folders, cairns, articles and settings will be replaced by those of the backup, as they were at that time.").
- **The window is unmounted during the restore.** Observed during implementation: deleting the models while the sidebar displays them crashes the app (reading `Feed.iconData` of a deleted subscription). `AppState.isRestoring` replaces `ContentView` with a progress indicator for the duration of the restore; the window is then rebuilt, on "All articles" (the remembered selection, whose identifiers no longer exist, is cleared).
- **The access entitlement is declared in `project.yml`**, from which XcodeGen generates `App/Cairn.entitlements`.
- **Settings applied after the restore**: written to `UserDefaults.standard`, which the `@AppStorage` observe; nothing else to do.

## Risks / Trade-offs

- [Ad hoc signature: an app-scoped bookmark might no longer resolve after a Cairn update] → verified in Cairn Dev: a bookmark created by one build still resolves after a new ad hoc signed build. Not verified between two published versions; if it happened, the error is shown in Settings and it is enough to choose the folder again.
- [iCloud Drive may not have downloaded an old backup (`.icloud` file)] → the restore goes through the system window, which downloads the chosen file; pruning only counts the `Cairn ….json` files present locally, at worst it keeps more than 7.
- [Larger file: all articles with their content and full text, and the icons] → the retention period bounds unkept articles to 30 days; a few MB for a few hundred articles, acceptable for 7 copies.
- [An article published since the backup is lost if it has left the feed] → inherent to any restore; those still in the feed come back unread.
- [No automated interface test] → `CairnCore` tested (backup → restore round trip); interface verified in Cairn Dev.
