# Design

## Context

The app declares a single scene `Window("Cairn", id: "main")` (plus `Settings`). With a single `Window` scene, SwiftUI terminates the application when this window is closed. Startup is launched by `.task { await state.launch() }` on the window's content: it replays each time the window appears, and `launch()` starts an unstructured task that checks the daily digest every minute.

## Goals / Non-Goals

**Goals:**
- Keep the app active without a window, without changing the scene structure.
- Guarantee a single daily digest loop per launch.

**Non-Goals:**
- Several main windows, menu bar icon.

## Decisions

- **Application delegate** (`@NSApplicationDelegateAdaptor`) that returns `false` from `applicationShouldTerminateAfterLastWindowClosed`. This is the standard AppKit mechanism. Alternative rejected: switching to `WindowGroup`, which does not quit on close but allows several main windows (⌘N) sharing the same state, which is not needed. Reopening through the Dock remains handled by SwiftUI for the `Window` scene.
- **`launched` guard in `AppState.launch()`** rather than moving the call out of the window. `AppState` lives as long as the app, so a boolean is enough. Alternative rejected: launching `launch()` from the delegate (`applicationDidFinishLaunching`), which requires passing the state to the delegate, for the same result.

## Risks / Trade-offs

- [Reopening the window no longer refreshes the feeds] → manual refresh (⌘R) remains available; acceptable because the daily digest refreshes by itself before summarizing.
- [The SwiftUI delegate might not reopen the window on a Dock click] → verified manually (relaunching the app: the window reappears).
