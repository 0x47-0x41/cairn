# Tasks

## 1. Model

- [x] 1.1 Add `Digest.isRead`, declared as `true` (value picked up by the SwiftData migration for existing digests) and set to `false` in `init`; verify with a test in `DigestTests` that a new `Digest` is unread, and `swift test` in CairnCore

## 2. Interface

- [x] 2.1 Mark read the digest displayed alone in `DigestView` (`.task(id:)` on the digest, like `ArticleDetailView`); verify in Cairn Dev that a click, opening the entry and the notification mark it read, and that a multi-selection does not
- [x] 2.2 Unread dot in the rows of `DigestListView`, sharing `UnreadDot` from `ContentView.swift` (make it non-private); verify on screen the alignment of read and unread rows
- [x] 2.3 "Mark as read / unread" in the list's context menu (whole batch, same `anyUnread` logic as articles) and by swiping right; verify in Cairn Dev both directions, on one and several digests
- [x] 2.4 Counter on the "Daily digests" entry of `SidebarView` via a `@Query` of unread digests; verify that it goes to 1 after "Generate a digest" and disappears once the digest is displayed

- [x] 2.5 Trash by swiping a row to the left, with the existing confirmation (`digestsToDelete`); verify in Cairn Dev that the swiped digest, selected or not, is deleted after confirmation

- [x] 2.6 "Select", "Unread only" and "Mark all as read" buttons in the digest list toolbar, like the articles one (`SelectionMark`, `TickOnClick` shared); the digest displayed by default is remembered so that the filter keeps it listed; verify in Cairn Dev the filter, the selection mode and Esc
- [x] 2.7 "Mark as read / unread" button in the digest reading pane toolbar, for the displayed digest or the selection; verify in Cairn Dev that a digest put back to unread keeps its dot while staying displayed

## 3. Verification

- [x] 3.1 Run `cairn-check` (CairnCore tests + Xcode build) and verify that it passes
- [x] 3.2 Verify with `cairn-run`, on the Cairn Dev data, that existing digests stay read after migration

## Workflow follow-up

- Archive the change after review, then tick the idea in the backlog (#20) if it appears there.
