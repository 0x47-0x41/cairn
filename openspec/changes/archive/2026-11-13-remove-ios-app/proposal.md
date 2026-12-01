# Proposal

## Why

Cairn is focusing on the Mac app. The iPhone/iPad app requires a paid Apple Developer account to be usable day to day (with a free Apple ID, the installed app expires after 7 days), and every feature currently has to be designed, coded and verified for two platforms. Removing iOS lightens the code and the maintenance.

## What Changes

- **BREAKING** Removal of the iPhone/iPad app: the `Cairn iOS` Xcode target disappears from `project.yml`, along with `iOS/Info.plist` and the iOS signing configuration (`Config/Signing.xcconfig`, the `Config/Local.xcconfig` entry in `.gitignore`).
- Removal of the iOS-specific code in `App/`: `#if os(iOS)` / `#else` branches (UIKit, `horizontalSizeClass`, stacked navigation, iPad sharing popover, pull to refresh, `scenePhase` lifecycle), and `App/BackgroundRefresh.swift` (iOS background tasks). The `#if os(macOS)` guards become useless and are removed: the Mac code stays as is.
- The features delivered since (sharing, feed discovery, full article, daily digest in the background when the window is closed) remain unchanged on Mac.
- README: removal of the prerequisites, commands, installation instructions and notes about iPhone/iPad.
- Specs: removal of the `ios-app` capability; `article-reading` no longer mentions iPhone or iPad.

Out of scope: rewriting the history (`CHANGELOG.md`, archived changes), any functional evolution of the Mac app.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `ios-app`: all its requirements are removed (no more iPhone/iPad app).
- `article-reading`: the "Title and actions of a selection" requirement now only targets the Mac.

## Impact

- `project.yml` (`Cairn iOS` target), `iOS/`, `Config/`, `.gitignore`.
- `App/`: `AppState`, `ArticleDetailView`, `BackgroundRefresh` (deleted), `CairnApp`, `ContentView`, `DigestNotifications`, `DigestViews`, `HTMLView`, `SidebarView`, `SourceIcon`.
- `README.md`, `openspec/specs/ios-app`, `openspec/specs/article-reading`.
- No impact on `CairnCore`, nor on the data or the `dev.cairn.Cairn` identifier of the Mac app.
