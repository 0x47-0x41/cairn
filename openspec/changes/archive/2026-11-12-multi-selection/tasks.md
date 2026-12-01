# Tasks

## 1. Selection rule in CairnCore

- [x] 1.1 Add `SelectionRule.restrict(old:new:groupable:)` (keeps the set if it has a single item or only groupable items, otherwise only the added item); verify with tests: adding a subscription to a subscription → two, adding a folder to two subscriptions → the folder alone, ⇧-click that adds several items including a non-groupable one → that item alone

## 2. Subscriptions in the sidebar

- [x] 2.1 Switch `SidebarView` to `Binding<Set<SidebarItem>>` and `ContentView` to `memory.item` + `multiFeeds` normalized by `SelectionRule`; list the articles of the selected subscriptions together (title "N subscriptions", no article memory); verify in the app that ⌘-click on two subscriptions lists their articles, that an added folder replaces the selection, and that after relaunch the last single entry is displayed
- [x] 2.2 Replace the sidebar rows' `.contextMenu` with a `contextMenu(forSelectionType: SidebarItem.self)` (cairn, folder, subscriptions) with "Move to" and "Delete N subscriptions…" on the batch (one confirmation, back to "All articles"); verify in the app that the menu of a cairn and of a folder is unchanged and that three subscriptions are moved and deleted at once
- [x] 2.3 Drag the subscription selection (`dragContainer` + `dragContainerSelection` + `draggable(containerItemID:)`); verify in the app that two subscriptions dragged onto a folder are filed there, and that an unselected subscription dragged goes alone

## 3. Articles

- [x] 3.1 Switch `ArticleListView` to a `Set` selection (binding described in the design: non-persistent `multiArticles`, memory and `pickedID` only for a single article); verify in the app that ⌘A selects everything without marking anything read, that a single click displays and marks one article read, and that returning to the entry restores the previously remembered article
- [x] 3.2 Generalize `KeepButton` and `unkeepConfirmation` to `[Article]` (keep or move the batch, "Remove from cairn" if all are kept, a single confirmation with the number of articles that have a note or tags); verify in the app on a mixed selection with two cairns, then with a single cairn
- [x] 3.3 Replace the rows' `.contextMenu` with `contextMenu(forSelectionType: PersistentIdentifier.self)`: keep, read/unread depending on the batch, open in browser (confirmation beyond 10), "Delete N articles…" if all are orphans; extend `onDeleteCommand` to the batch; verify in the app the menu on a selected row (batch) and on a row outside the selection (that row alone)
- [x] 3.4 Add `SelectionSummary` ("N articles selected") in the reading pane with the batch toolbar; verify in the app the display for three articles, the stable position of the list buttons, and the return to the article on a single click

## 4. Digests

- [x] 4.1 Switch `DigestListView` to a `Set` selection, `DigestDeleteConfirmation` to `[Digest]` ("Delete N digests?"), and display `SelectionSummary` ("N digests selected") with the trash button in the pane; verify in the app the deletion of two test digests with the Delete key and with the trash button, then the display of the remaining digest

## 5. Integration

- [x] 5.1 Run `swift test` and build the app; verify that everything passes
- [x] 5.2 Walk through the scenarios of the four deltas in `specs/` in the app (via accessibility) and list for the user those that need a real ⌘-click to check by hand

## Workflow follow-up

- Archive the change once validated (`/opsx:archive`).
