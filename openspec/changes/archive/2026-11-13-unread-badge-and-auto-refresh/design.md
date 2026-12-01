# Design

## Context

`AppState.launch()` refreshes once then starts a loop that checks every minute whether the daily digest is due. `AppState.refresh()` ignores a call while a refresh is in progress. The unread count of "All articles" comes from a `@Query` in `SidebarView`, which only exists with the window open; with the window closed, the app still runs (app-lifecycle) and only a refresh can change that count. See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- Correct badge with the window open or closed, with no additional background task.
- Automatic refresh that survives sleep and setting changes, like the daily digest.

**Non-Goals:**
- Background refresh when the app is quit (no agent or system scheduled task).
- Per-subscription frequency, or honoring the feeds' frequency hints (`ttl`, `Cache-Control`).
- New-article notifications.

## Decisions

- **A one-minute loop, like the digest.** It compares `Date.now` to `lastRefresh + interval` and calls `refresh()` when it is exceeded. It rereads the setting on each turn: a frequency change applies within the minute, and so does waking from sleep. Rejected alternative: a `Task.sleep` of the interval's duration, which sees neither sleep nor a setting change. It is started in `launch()` after the first refresh, next to the digest loop, but separate from it: the digest itself calls `refresh()`, and the two remain independent.
- **`lastRefresh` in memory in `AppState`**, updated at the end of `refresh()`, so also by ⌘R, launch and the digest. No need to store it: every launch refreshes.
- **`refreshInterval` setting in minutes** (`@AppStorage`, integer), 30 by default, 0 for Never. "Refresh subscriptions" `Picker` in a new section at the top of Settings, above Display: it concerns subscriptions, not display.
- **The badge goes through `NSApp.dockTile.badgeLabel`**, the native app badge API. A single `AppState.updateBadge(unread:)` function takes the sidebar's unread count when it provides one, otherwise reads it with `context.fetchCount` (same predicate as its `@Query`), and sets `badgeLabel` to `nil` at zero or if the `showsDockBadge` setting is disabled. Found at implementation: `fetchCount` does not see a mark that has not been saved yet, hence the count passed by the sidebar.
- **Badge authorization.** Found at implementation: macOS does not show `badgeLabel` without the `.badge` notification authorization. `DigestNotifications.requestAuthorization()` now requests `.alert`, `.sound` and `.badge` at once: macOS only asks the question once, an option added later would never be offered. It is called at launch when the badge is enabled (so at first launch, default value) and when the user turns the switch on. Alerts remain governed by "Notify me when the digest is ready". A denial (`badgeSetting == .disabled`) shows a section footer text in Display, as for the digest notification.
- **When the badge is updated:** at the end of every `refresh()` (covers the closed window and launch); in `SidebarView` on `onChange` of the unread count (reading, marking, deletion, window open); and when the switch changes in Settings. Rejected alternative: observing `ModelContext` saves, which arrive deferred with autosave and add nothing more.
- **"Badge on the icon" switch** in the Display section, key `showsDockBadge`, true by default.

## Risks / Trade-offs

- [A notification authorization request from the very first launch] → user's choice, for a badge enabled by default; the request also covers the digest notification, which will not ask again.

- [A failing automatic refresh shows the app's error alert, every 30 minutes if the failure persists] → `refreshAll` already isolates errors per feed and only throws for a storage error, which is rare; a network outage does not trigger an alert.
- [The toolbar's refresh indicator also spins during an automatic refresh] → intended: it is the same refresh, and ⌘R is ignored during that time.
- [A mark made with the window closed (none is possible today) would not update the badge before the next refresh] → no reading action exists without a window.
- [No automated UI testing] → verifications in Cairn Dev, see tasks.md.
