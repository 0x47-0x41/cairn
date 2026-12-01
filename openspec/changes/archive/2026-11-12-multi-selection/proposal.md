# Proposal

## Why

All of Cairn's actions currently apply to a single item at a time: keeping ten articles, marking twenty as read, filing five subscriptions into a folder or erasing a week of digests takes as many clicks as there are items. Multi-selection, standard on macOS (⌘-click, ⇧-click, ⌘A), makes it possible to act on a batch with a single gesture.

## What Changes

- **Articles**: selecting several articles in all lists ("All articles", subscription, folder, cairn, tag). The right-click menu and the reading pane buttons then apply to the whole selection: keep in a cairn (or move there), remove from the cairn, mark read or unread, open in the browser, delete orphan articles. A single confirmation for the batch when one is required.
- **Digests**: selecting several digests and deleting the batch (right-click, Delete key, trash button), with a single confirmation.
- **Subscriptions**: selecting several subscriptions in the sidebar; their articles are listed together, as for a folder. Moving the batch to a folder (menu or drag and drop) and deleting the batch with a single confirmation. The other entries ("All articles", folders, cairns, tags, "Digests") stay single-selection.
- **Reading pane**: with several items selected, it displays "N articles selected" (or "N digests selected") and the common actions, like Mail. Articles in a multi-selection are not automatically marked read.
- The selection memory (per entry and across launches) stays at a single item: a multi-selection is not remembered.

## Capabilities

### New Capabilities
_None._ Multi-selection extends the existing capabilities.

### Modified Capabilities
- `article-reading`: selecting several articles, displaying a multi-selection in the reading pane, marking the batch read or unread, opening the batch in the browser.
- `cairn`: keeping, moving, removing and deleting (orphans) several articles at once.
- `feed-subscriptions`: selecting several subscriptions, moving and deleting the batch.
- `daily-digest`: selecting and deleting several digests.

## Impact

- App only (`ContentView`, `ArticleDetailView`, `SidebarView`, `DigestViews`): selections going from an identifier to a set, selection context menus, "N selected" view.
- `CairnCore`: "batch" variants of a few `Library` operations if needed (keep, remove, delete), tested like the single operations. No model or data change.
- No new dependency.
