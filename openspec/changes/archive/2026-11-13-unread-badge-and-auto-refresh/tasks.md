# Tasks

## 1. Automatic refresh

- [x] 1.1 Add `lastRefresh` to `AppState`, updated at the end of `refresh()`, and the `refreshInterval` key (minutes, 30 by default, 0 = Never)
- [x] 1.2 In `launch()`, start a one-minute loop that calls `refresh()` when the interval has elapsed since `lastRefresh` and the frequency is not Never; verify in Cairn Dev with 15 minutes, then that with Never no automatic refresh takes place
- [x] 1.3 Verify that switching from 30 to 15 minutes 20 minutes after the last refresh triggers a refresh within the minute, and that the loop runs with the window closed
- [x] 1.4 Add the "Refresh subscriptions" `Picker` (Never, 15 min, 30 min, 1 h, 2 h) in a section at the top of `SettingsView`; verify with a screenshot

## 2. Dock badge

- [x] 2.1 Add `AppState.updateBadge()` (unread count via `fetchCount`, `showsDockBadge` setting true by default, `nil` at zero) and call it at the end of `refresh()`
- [x] 2.2 Call `updateBadge()` from `SidebarView` when the unread count changes; verify in Cairn Dev that reading an article or "Mark all as read" updates the badge, and that it disappears at zero
- [x] 2.3 Add the "Badge on the icon" switch in the Display section of `SettingsView`, which updates the badge immediately; verify with a screenshot of the Dock
- [x] 2.4 Request badge authorization (`.badge` added to `DigestNotifications.requestAuthorization()`) at launch when the badge is enabled and when the switch is turned on; show a text in Display when they are denied; verify that the badge appears once authorization is granted

## 3. Integration

- [x] 3.1 Build the app (`xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build`) and verify `BUILD SUCCEEDED`
