# Proposal

## Why

Cairn only fetches feeds at launch and on ⌘R: left open all day, it no longer shows new articles until you think to refresh. And nothing outside the window indicates there are articles to read, even though the app stays in the Dock with the window closed.

## What Changes

- Automatic refresh of all subscriptions as long as Cairn runs, with the window open or closed. Frequency configurable in Settings: Never, 15 min, 30 min, 1 h, 2 h; 30 min by default.
- The interval starts from the last refresh, whatever it was (launch, ⌘R or automatic). An automatic refresh is never started while another is in progress.
- Badge on the Dock icon with the number of unread articles, the same as that of "All articles". No badge at zero.
- "Badge on the icon" switch in Settings > Display, enabled by default.
- macOS only shows the badge with badge authorization: Cairn requests it at first launch (badge enabled by default), in the same request as the digest notifications, and Settings flag a denial.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `feed-fetching`: new automatic refresh and its frequency setting.
- `article-reading`: unread-count badge on the Dock icon and its setting.

## Impact

- `App/AppState.swift`: date of the last refresh, automatic refresh loop started by `launch()`, badge update after each refresh.
- `App/DigestViews.swift` (`SettingsView`): frequency choice and badge switch.
- `App/DigestNotifications.swift`: the authorization request includes badges.
- `App/SidebarView.swift`: updates the badge when the unread count changes (reading, marking).
- No impact on `CairnCore` or on stored data; two new preference keys.
