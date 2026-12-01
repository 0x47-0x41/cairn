# Proposal

## Why

Cairn only exists on Mac: it is impossible to follow your feeds on iPhone or iPad. The whole core (`CairnCore`: SwiftData models, feeds, OPML, summaries) is already cross-platform Swift, apart from image decoding; the interface is SwiftUI with `NavigationSplitView`. An iOS version is mostly a matter of adjustments, not a rewrite.

## What Changes

- New universal iOS app target (iPhone and iPad), built from the same `App/` sources and the same `CairnCore` package as the Mac app.
- The iOS app is **standalone**: its library (subscriptions, articles, cairns, tags, summaries) stays on the device. No synchronization with the Mac; you move your subscriptions from one device to the other through OPML export/import.
- Installation through Xcode on your own devices (automatic signing with your Apple team). No TestFlight, no App Store, no change to the Mac release script.
- Adapted layout: three columns on iPad, stacked navigation on iPhone (standard `NavigationSplitView` behavior).
- Commands currently reserved for the Mac menu bar (import/export OPML, Settings, text size, icons in the list) become accessible from the interface on iOS. On iPad with a keyboard, the existing shortcuts (⌘N, ⌘R, ⌘F, ⌘+, ⌘−, ⌘0) remain valid.
- Settings (digest time, engine, Ollama, retention) open in a sheet instead of a Settings window.
- The daily digest is produced while the app is in the foreground (at launch or on return to the app if the time has passed): iOS does not let the app run in the background.
- Ollama remains usable through a server on the local network ("local network" permission and unencrypted HTTP to the local network).
- The Mac app adopts the same selection mode as the iPhone and the same "+" button in the sidebar; the rest of its behavior does not change.

## Capabilities

### New Capabilities
- `ios-app`: what differs on iPhone and iPad — installation, device-specific data, layout, access to commands without a menu bar, settings, lifecycle and daily digest in the foreground, access to the local network Ollama server.

### Modified Capabilities
- `article-reading`: an explicit selection mode ("Select" button, checkboxes, "N selected" title, actions under the list), shared by Mac and iPhone; the reading pane of a selection no longer has actions on Mac.

## Impact

- `project.yml`: new iOS target (iOS 27 deployment, iPhone + iPad, automatic signing, local network Info.plist).
- `CairnCore/Package.swift`: iOS platform added. `FeedIcon.swift`: image decoding without AppKit.
- `App/`: AppKit code isolated behind `#if os(macOS)` or replaced by common APIs (`CairnApp`, `HTMLView`, `SourceIcon`, `SidebarView`); addition of an actions menu and a Settings sheet for iOS.
- `README.md`: instructions to build and install on iPhone/iPad.
- No new dependency. No data model change.
