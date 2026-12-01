# Tasks

## 1. Model and library

- [x] 1.1 Add `Cairn` and `Article.cairn` in `Models.swift` (registered in `CairnStore.container`); in `Library`: `keep(_:in:)` (which also moves an already kept article), `unkeep(_:)` which clears `cairn`, `createCairn`, `rename`, `delete` (error `CairnError.lastCairn`), `ensureCairn`, name check shared with folders; tests: keep in a cairn, move that keeps note and tags, duplicate refused, last cairn not deletable, deletion that removes the articles (note and tags cleared), `ensureCairn` on a database with no cairn and kept articles then a second run with no effect; `swift test` passes

## 2. Launch and lists

- [x] 2.1 Call `ensureCairn` in `AppState.launch` before the purge; in `ContentView`: `SidebarItem.cairn(id)` and `.tag(id, key)`, articles of the cairn (and of the tag in that cairn) sorted by keep date, titles, canonicalization and fallback to "All articles" if the entry has disappeared; check that the build succeeds

## 3. Sidebar

- [x] 3.1 In `SidebarView`: "Cairns" section with "+" ("New cairn…"), each cairn followed by its indented tags, context menu "Rename…" / "Delete cairn…" (disabled for the last one, confirmation with the article count, fallback to "All articles" if the displayed cairn is deleted); name alert shared by folders and cairns; check that the build succeeds

## 4. Keep in a cairn

- [x] 4.1 `KeepButton`: toggle button with a single cairn, otherwise a menu of cairns (current one checked, choosing another cairn moves) and "Remove from cairn"; same content under "Keep in cairn" in the articles' context menu; check that the build succeeds

## 5. Verification

- [x] 5.1 Check in the app with screenshots and the sqlite database (database backed up before, restored after): at first launch, already kept articles are in "Cairn" with notes and tags; with a single cairn, "Keep" acts directly; create "Pro", duplicate refused; keep an article in "Pro" via the button and via right-click; move an annotated article to another cairn; tags displayed under the right cairn and filter by tag; search in a cairn; rename; delete a cairn with confirmation and article count; last cairn not deletable
