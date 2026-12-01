# Tasks

## 1. "All articles" counter

- [x] 1.1 In `App/SidebarView.swift`, add a `@Query` of unread articles (`#Predicate { !$0.isRead }`) and `.badge(...count)` on the "All articles" label, like `.badge(feed.unreadCount)` for subscriptions (a badge at 0 is not shown); verify that `xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build` succeeds
- [x] 1.2 Verify in the app: the displayed number equals the number of `ZISREAD = 0` articles in the database; selecting an unread article with the keyboard lowers it by 1; turning on the "Unread" filter does not change it; a kept unread article without a subscription is counted (or, if there is none, verify that the query does not filter on the subscription)
