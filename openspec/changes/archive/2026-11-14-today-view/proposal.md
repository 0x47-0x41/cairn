# Proposal

## Why

To see what just came out, you have to scan "All articles" and spot the dates. A "Today" view gives the day's articles at once, across all subscriptions.

## What Changes

- "Today" entry in the sidebar, under "All articles": the articles published since midnight (local time), with the day's unread count.
- It behaves like "All articles": search, "Unread" filter, order, next unread, remembered selection.
- No global "Unread" view: "All articles" with the "Unread only" filter already does it.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `article-reading`: "Today" view.

## Impact

- `App/ContentView.swift` (`SidebarItem.today`, title, list), `App/SidebarView.swift` (entry and counter).
