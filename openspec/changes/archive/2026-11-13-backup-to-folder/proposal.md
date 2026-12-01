# Proposal

## Why

Everything the user has built in Cairn lives in a single local database: their subscriptions sorted into folders, their cairns of kept articles with their notes and tags, their settings. A failing disk, a corrupted database or a wrong move, and everything is lost: the OPML export is manual and only covers subscriptions. We need an automatic backup, outside the database, that can be re-imported.

## What Changes

- Automatic backup, once a day, to a JSON file written in a folder chosen once in Settings, for example a Cairn folder in iCloud Drive.
- The backup contains the subscriptions (title, address, folder, icon, "Always load full articles" option), the folders, the cairns, all articles with their read state (and for kept ones their cairn, note and tags; summary and full text for all) and the app's settings.
- It does not contain the daily digests or the interface state (selection, last digest attempt).
- The 7 most recent backups are kept in the folder; older ones are deleted.
- New "Backup" section in Settings: chosen folder, date of the last backup or error, "Back up now", "Restore…".
- Restoring a backup replaces, after confirmation, subscriptions, folders, cairns, articles and settings with those of the file, each article getting its read state back, then refreshes the feeds.
- With no folder chosen, nothing is backed up automatically (current behavior).

## Capabilities

### New Capabilities

- `backup`: automatic backup to a chosen folder, retention of copies, restore.

### Modified Capabilities

None.

## Impact

- `CairnCore`: backup format (`Codable` structures), creation from the database and restore into the database, with tests.
- `App/`: daily scheduling in `AppState`, folder access through a security-scoped bookmark, Settings section, restore confirmation.
- `App/Cairn.entitlements`: `com.apple.security.files.bookmarks.app-scope` entitlement to keep access to the chosen folder.
- No database migration.
