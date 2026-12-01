# Proposal

## Why

Daily digests pile up in their list without any way to tell which ones have already been read: you have to remember the dates. A read / unread state, as for articles, shows at a glance that a new digest is waiting.

## What Changes

- A digest that has just been produced is unread; it becomes read as soon as it is displayed alone in the reading pane (click in the list, notification, or opening the entry that displays it).
- The digest list shows a dot in front of each unread digest, the same as for articles.
- "Mark as read / unread" in the list's context menu (one or several digests) and by swiping a row to the right, like for articles.
- The "Daily digests" entry in the sidebar shows the number of unread digests.
- Digests that already exist before the update are considered read.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `daily-digest`: read / unread state of daily digests.

## Impact

- `CairnCore/Sources/CairnCore/Models.swift`: `Digest.isRead`.
- `App/DigestViews.swift`: dot, context menu, swipe, marking on display.
- `App/SidebarView.swift`: counter of the "Daily digests" entry.
- No change to the backup (it does not contain digests) or to the Dock badge (it counts articles).
