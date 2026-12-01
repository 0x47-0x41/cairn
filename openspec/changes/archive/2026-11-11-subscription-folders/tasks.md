# Tasks

## 1. Model and library

- [x] 1.1 Add `Folder` (`name`, `key`, `feeds`, nullify relationship inverse of `Feed.folder`) in `CairnCore/Sources/CairnCore/Models.swift` and register it in `CairnStore.container`; add to `Library` `createFolder(named:)`, `rename(_:to:)`, `move(_:to:)`, `delete(_ folder:)` (empty name or duplicate by key → `CairnError.duplicateFolder` error/rejection); tests: creation, duplicate "swift"/"Swift", renaming, moving, deletion that keeps the subscriptions at the root; `swift test` passes

## 2. OPML with folders

- [x] 2.1 `OPMLFeed.folder`; `OPML.parse` assigns each feed its top-level folder, `OPML.export` groups feeds by folder; `Library.importOPML` creates/reuses folders by key for the added feeds only, `exportOPML` passes the folder along; adapt `parseFlattensFolders` (Deep → "Swift", top level without a folder), add: existing folder reused, reimport without folder change, export then reimport into an empty database recreates the same folders; `swift test` passes

## 3. Sidebar

- [x] 3.1 In `App/SidebarView.swift`: collapsible folders (collapsed state kept on this Mac) with icon, unread total and context menu "Rename…" / "Delete folder", subscriptions without a folder at the root; "+" becomes a menu "Add Subscription…" / "New folder…" with name entry; subscription context menu "Move to" (folders + "No folder"); drag a subscription onto a folder or onto the section header; check that the build succeeds

## 4. Folder view

- [x] 4.1 In `App/ContentView.swift`: `SidebarItem.folder`, articles of the folder's subscriptions, title = folder name, identifier canonicalization at launch and return to "All articles" if the folder no longer exists or is deleted while displayed; check that the build succeeds

## 5. Verification

- [x] 5.1 Check in the app with screenshots and the sqlite database: the existing database opens with all its subscriptions and articles; create, rename, delete a folder (subscriptions kept); duplicate refused; file by drag and drop and by "Move to"; folder counter = sum; collapsed state kept after relaunch; folder view with search, filter and remembered selection; import of an OPML with folders and export that contains them
