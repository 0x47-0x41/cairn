# Proposal

## Why

Closing Cairn's window quits the application. The daily digest can then no longer be produced at the scheduled time, and reopening Cairn replays the whole startup. On a Mac, the expected behavior of an app of this kind (like Mail) is that it stays active without a window and only stops on ⌘Q.

## What Changes

- Closing the main window no longer quits the application: it stays in the Dock and keeps running.
- Clicking the Dock icon (or relaunching the app) reopens the main window.
- ⌘Q (Cairn > Quit Cairn) still quits the application, saving the changes in progress.
- The startup work (cairn preparation, purge, refresh, daily digest scheduling) only runs once per launch, even if the window is closed then reopened.
- The daily digest is produced at the set time as long as the app is running, window open or not.
- Out of scope: menu bar icon, launch at login, automatic refresh when the window is reopened.

## Capabilities

### New Capabilities
- `app-lifecycle`: application lifecycle — window closing, reopening, quitting, single startup.

### Modified Capabilities
- `daily-digest`: the "Daily digest time" requirement specifies that the digest is produced as long as the app is running, even with no window open.

## Impact

- App: `CairnApp.swift` (application delegate that keeps the app active when the last window closes), `AppState.swift` (`launch()` executed only once).
- No new dependency, no change to `CairnCore` or to the data.
