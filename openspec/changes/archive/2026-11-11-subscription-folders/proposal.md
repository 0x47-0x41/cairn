# Proposal

## Why

With many subscriptions, the sidebar becomes a long flat list: impossible to group sources by theme or to read all the articles on one topic at once. OPML files from other readers already contain these folders, but Cairn ignores them on import.

## What Changes

- The user can create subscription folders (a single level, no subfolders) from the "+" of the Subscriptions section, which now offers "Add Subscription…" and "New folder…".
- A subscription is in at most one folder. It is filed by drag and drop onto a folder, or by right-click > "Move to" (with "No folder" to bring it back to the root).
- In the sidebar, a folder collapses, shows the unread total of its subscriptions, and selecting it lists the articles of all its subscriptions. Subscriptions outside a folder stay at the root of the section.
- Right-click on a folder: "Rename…" and "Delete folder". Deletion keeps the subscriptions and their articles, put back at the root.
- A folder's view behaves like a subscription's: search, "Unread" filter, default selection and remembered selection.
- **BREAKING (behavior)**: OPML import no longer flattens feeds; it recreates the folders. OPML export writes the folders.

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `feed-subscriptions`: addition of folders (creation, filing, renaming, deletion); OPML import and export keep the folders instead of ignoring them.
- `article-reading`: addition of the folder view (list of the articles of its subscriptions, with search, filter and selection like the other entries).

## Impact

- **Data**: new `Folder` model (SwiftData, CloudKit-compatible) and optional relationship `Feed.folder`. Existing subscriptions have no folder: no manual migration.
- **Code**: `CairnCore` (`Models`, `OPML` parse/export with folders, `Library` import/export and folder operations, tests); `App/SidebarView.swift` (Subscriptions section, "+" menu, drag and drop, context menus); `App/ContentView.swift` (`SidebarItem.folder`, folder view list and title, selection memory).
- **Dependencies**: none new.
