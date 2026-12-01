# Tasks

## 1. App lifecycle

- [x] 1.1 Add in `App/CairnApp.swift` an `AppDelegate` (`@NSApplicationDelegateAdaptor`) that returns `false` from `applicationShouldTerminateAfterLastWindowClosed`; verify: after ⌘W, the Cairn process is still running with 0 windows
- [x] 1.2 Verify that relaunching the app with no window open reopens the main window (`open Cairn.app`: 1 window)
- [x] 1.3 Verify by hand that clicking the Dock icon reopens the window, and that ⌘Q quits the app with the window closed while keeping the last modification

## 2. Single startup

- [x] 2.1 Add a `launched` guard to `AppState.launch()` so that it only runs once per launch; verify: the build succeeds and reopening the window triggers neither purge nor refresh
