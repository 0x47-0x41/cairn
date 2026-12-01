# Tasks

## 1. Swipe

- [x] 1.1 `ContentView`: `.swipeActions(edge: .leading)` on the row with the read / unread button (same labels and symbols as the article menu), on the row's article alone; check in Cairn Dev with the trackpad that the selection does not change and that the unread counter follows
- [x] 1.2 `.swipeActions(edge: .trailing)`: `ReadLaterButton`, then the keep / remove button only for a kept article or if there is only one cairn (simple button, never the cairns menu, which a swipe cannot open); removal through `articlesToUnkeep` for the confirmation; check in Cairn Dev with one and two cairns, and the removal of an annotated article
- [x] 1.3 Action colors (read: accent, Read later: orange, remove: destructive) and `allowsFullSwipe` only for read / unread; check that a full swipe to the left removes nothing from a cairn

## 2. Verification

- [x] 2.1 Spec scenarios in Cairn Dev, in selection mode too (the swipe stays without effect on the checked boxes); `swift test` green and `BUILD SUCCEEDED`
