# Tasks

## 1. Format and logic (CairnCore)

- [x] 1.1 Add `CairnCore/Sources/CairnCore/Backup.swift`: versioned `Codable` structures (subscriptions, folders, cairns, kept articles, settings as simple JSON values)
- [x] 1.2 Add `Library.makeBackup(context:settings:)` (subscriptions, folders, cairns, kept articles only)
- [x] 1.3 Add `Library.restore(_:context:)`: decodes and validates before any deletion, deletes articles, subscriptions, folders, tags and cairns (not the daily digests), recreates everything, then `ensureCairn`
- [x] 1.4 Tests in `BackupTests`: full round trip (folders, full-articles option, cairn, note, tags, summary), unkept articles excluded, restore that replaces a subscription absent from the backup, unreadable file or unknown version with no effect, no duplicate after ingesting a restored kept article; `swift test` green

## 2. Writing to the folder (App)

- [x] 2.1 Add the `com.apple.security.files.bookmarks.app-scope` entitlement (in `project.yml`, which generates `App/Cairn.entitlements`)
- [x] 2.2 Add the folder choice (`fileImporter` on `.folder`), the security-scoped bookmark in `UserDefaults`, and its resolution (stale bookmark recreated, unreadable one reported)
- [x] 2.3 Write the backup `Cairn <yyyy-MM-dd HHmm>.json` atomically, then delete the `Cairn ….json` files beyond the 7 most recent; verify in Cairn Dev with a folder containing another file
- [x] 2.4 Schedule: at launch after the first refresh and in a one-minute loop, if a folder is chosen and the last backup is more than 24 h old; after a failure, wait one hour; verify by moving `backupLastDate` back in Cairn Dev

## 3. Settings and restore

- [x] 3.1 Add the "Backup" section: folder and "Choose…", date of the last backup or error, "Back up now"; verify on a screenshot
- [x] 3.2 Add "Restore…": file choice, destructive confirmation, restore, context save, refresh; verify in Cairn Dev that after deleting a subscription and a cairn, the restore brings them back with the settings
- [x] 3.3 Verify that a bookmark saved by one build still resolves after a new build of Cairn Dev; otherwise, note the observed behavior in design.md

## 4. All articles and icons

- [x] 4.1 Back up all articles (kept or not, with `isKept`, optional cairn, `sourceIconData`) and the subscription icon (`iconData`, `iconCheckedAt`); restore them
- [x] 4.2 Tests: read state of a restored unkept article, restored subscription icon, no duplicate on refresh for a restored unkept article; `swift test` green
- [x] 4.3 Verify in Cairn Dev that after a restore, unkept articles get their read state back and the subscription its icon

## 5. Integration

- [x] 5.1 Build the app (`xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build`) and verify `BUILD SUCCEEDED`
