# Proposal

## Why

A subscription's title comes from the feed and cannot be changed, yet many feeds have a long or unhelpful title. And a tag, once created, can be neither renamed nor deleted: a typo or a duplicate ("AI" and "artificial intelligence") stays forever.

## What Changes

- "Rename…" in a subscription's context menu: the new title replaces the feed's everywhere (sidebar, list, articles already received) and survives refreshes.
- "Rename…" and "Delete tag…" in the context menu of a sidebar tag. The renaming applies to all cairns; a name already carried by another tag merges the two. Deletion removes the tag from all articles, after confirmation.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `feed-subscriptions`: rename a subscription.
- `cairn`: rename, merge and delete a tag.

## Impact

- `CairnCore`: `Library.rename(_:to:)` for `Feed` and `Tag`, `Library.delete(_ tag:)`, empty-name errors; tests.
- `App/SidebarView.swift`: menu entries, name alert, deletion confirmation, selection updated.
