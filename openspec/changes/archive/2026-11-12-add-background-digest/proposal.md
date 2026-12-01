# Proposal

## Why

On iPhone and iPad, the daily digest is only produced if Cairn is on screen: in the morning, you have to open the app then wait for the refresh and the AI engine. On Mac, the digest is produced fine in the background, but nothing tells you it is ready. A daily digest is only useful if it arrives on its own.

## What Changes

- iOS: background refresh of subscriptions, when the system allows it, so that the list is up to date on opening.
- iOS: production of the daily digest in the background at the set time (best effort: iOS decides the exact moment). If the engine cannot work in the background, the digest is produced on return to the app, as today.
- Mac and iOS: "Your daily digest is ready" notification when an automatic digest is produced while Cairn is not in the foreground; tapping it opens that digest.
- "Notify me when the digest is ready" setting in the Daily digest section, off by default; turning it on requests notification permission.
- **BREAKING** (behavior): the iOS requirement "Daily digest in the foreground" is replaced.

## Capabilities

### New Capabilities

_None._

### Modified Capabilities

- `daily-digest`: notification when the automatic digest is ready, and its setting.
- `ios-app`: the daily digest and the refresh can happen in the background; "Daily digest in the foreground" is removed.

## Impact

- `App/CairnApp.swift` (iOS scene background task, notification delegate), `App/AppState.swift` (digest production outside the foreground, notification), `App/DigestViews.swift` (setting), `DigestSettings`.
- `project.yml`: iOS `UIBackgroundModes` (`fetch`) and `BGTaskSchedulerPermittedIdentifiers`.
- System frameworks: BackgroundTasks (iOS), UserNotifications (Mac and iOS). No external dependency.
- Nothing on the macOS side when the app is quit: no process runs (unchanged).
