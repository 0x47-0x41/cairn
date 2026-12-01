# Tasks

## 1. Multiplatform CairnCore

- [x] 1.1 Add `.iOS(.v27)` to the `platforms` of `CairnCore/Package.swift`; check that `swift build` still passes on Mac
- [x] 1.2 In `FeedIcon.swift`, replace `NSImage` with ImageIO (`CGImageSource`) to validate the downloaded icon, and make `isVisible` take a `CGImage`; remove `import AppKit`. Check that `swift test` passes (the `FeedIconTests` tests, including the ghost icon and the oversized icon, stay green; the tests may keep AppKit, they run on Mac)
- [x] 1.3 In `Summarizer.swift`, replace "This Mac" with "This device" and "System Settings" with "Settings" in `AppleSummarizer.message(for:)`; check `swift test` and that `grep -rn "This Mac" CairnCore/Sources` is empty
- [x] 1.4 Check that the package builds for iOS: `xcodebuild -scheme CairnCore -destination 'generic/platform=iOS Simulator' build` succeeds

## 2. iOS target

- [x] 2.1 Add the `Cairn iOS` target to `project.yml` (`platform: iOS`, `deploymentTarget` iOS 27.0, `TARGETED_DEVICE_FAMILY: "1,2"`, `sources: [App]`, `CairnCore` dependency, `PRODUCT_BUNDLE_IDENTIFIER: dev.cairn.Cairn-$(DEVELOPMENT_TEAM)`, `CODE_SIGN_STYLE: Automatic`, `DEVELOPMENT_TEAM` via `Config/Signing.xcconfig` → unversioned `Config/Local.xcconfig`, `GENERATE_INFOPLIST_FILE`, `AppIcon` icon, `INFOPLIST_KEY_UILaunchScreen_Generation: YES`, iPhone/iPad orientations); check that `xcodegen` generates a project with the `Cairn` and `Cairn iOS` schemes
- [x] 2.2 Add `NSLocalNetworkUsageDescription` to the iOS target (text: access to the Ollama server on the local network) and `NSAppTransportSecurity > NSAllowsLocalNetworking = YES` via `info.properties`; check they are present in the built product's Info.plist

## 3. Shared Mac/iOS app code

- [x] 3.1 `CairnApp.swift`: keep the delegate, the `Window` scene, the `Settings` scene and the `willTerminate` observation under `#if os(macOS)`; on iOS, a `WindowGroup` with the same content, `.commands { CairnCommands(state:) }`, and `state.save()` when `scenePhase` goes to `.background`. Put `AppDelegate` under `#if os(macOS)`
- [x] 3.2 `HTMLView.swift`: `LinkOpener` opens the link with `NSWorkspace` on Mac and `UIApplication.shared.open` on iOS; `import AppKit` under `#if os(macOS)`
- [x] 3.3 `SourceIcon.swift`: `DecodedIcon` decodes via ImageIO into a `CGImage` and the view displays `Image(decorative:scale:)` on both platforms; `articleRowSide` keeps `NSLayoutManager` under `#if os(macOS)` and uses `UIFont.preferredFont(forTextStyle:).lineHeight` on iOS. Check on Mac that round / cut-out icons display as before
- [x] 3.4 `SidebarView.swift`: `ActionMenu`/`NSMenu` under `#if os(macOS)`; on iOS, the "+" button becomes a SwiftUI `Menu` ("Add Subscription…", "New folder…") and a "…" menu in the sidebar toolbar holds "Import OPML…", "Export OPML…", "Settings…"
- [x] 3.5 Add `isShowingSettings` to `AppState` and, under `#if os(iOS)`, present from `ContentView` a `NavigationStack { SettingsView() }` sheet with an "OK" button
- [x] 3.6 `SettingsView`: under `#if os(iOS)`, add a "Display" section with the text size (−/+ buttons and "Actual Size" via `TextScale.stepped`, bounded by `TextScale.range`) and the "Icons in the Article List" checkbox (`showListIcons`)
- [x] 3.7 Add `.refreshable { await state.refresh() }` to the article list and, under `#if os(iOS)`, an `EditButton` in its toolbar for multiple selection
- [x] 3.8 Check that both targets build: `xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build` and `xcodebuild -scheme 'Cairn iOS' -destination 'generic/platform=iOS Simulator' -derivedDataPath build build` succeed without new warnings
- [x] 3.9 Update the README: iOS prerequisites, simulator build command, installation on a device (`Config/Local.xcconfig` then `xcodegen`, choosing the device in Xcode, free 7-day profile), device-specific data and transfer via OPML, ATS limitation for public `http://` feeds, Ollama on the local network (`OLLAMA_HOST=0.0.0.0`); check that the README commands run as written

## 3bis. Adjustments after trying on iPhone

- [x] 3.10 Adding a subscription on iOS in the same alert as "New folder" (URL field, Cancel/Add, error in the message alert); add logic shared with the Mac sheet; check on iPhone
- [x] 3.11 Sidebar "+" button in the toolbar, on iOS and on Mac (subscription, folder, cairn); check that the "Cairns" and "Subscriptions" headers no longer have a button
- [x] 3.12 Selection mode shared by Mac/iPhone: "Select" button, checkboxes, "N selected" title, actions under the list, exit that clears the selection (Esc on Mac); check on both platforms
- [x] 3.13 Article bar in the order Summarize · Keep · Unread · Safari, "unread" icon with a center dot, return to the list after "unread" on iPhone
- [x] 3.14 Declare the OPML type (`org.opml.opml`, extension `.opml`, conforming to XML) in the Info.plist of the Mac and iOS apps: without the declaration, the iPad file picker grayed out the file; check the import on iPad

## 4. Verification on simulators

- [x] 4.1 iPhone simulator: add a subscription, tap an article (full screen, marked read, back to the list), pull to refresh, search, keep in a cairn, open a link (Safari), import and export an OPML via the "+" menu, change the text size in Settings. Also check that at launch the app does not directly open a remembered article; otherwise, do not restore the article selection in compact width
- [x] 4.2 iPad simulator: three columns in landscape, multiple selection via "Edit", context menu by long press, ⌘N/⌘R/⌘F/⌘+ shortcuts with the Mac keyboard
- [x] 4.3 Lifecycle and digest: keep an article, send the app to the background, terminate it from the app switcher, relaunch → the article is kept. Set the digest time just before now, send the app to the background, come back after the time → the day's digest is produced (Ollama on the host Mac: `http://localhost:11434` works from the simulator)
- [x] 4.4 Mac app: launch and check that nothing has changed (single window, File/View menus, Settings ⌘,, closing the window keeps the app in the Dock, source icons)

Verified without interaction (iPhone 18 Pro and iPad Pro 11" on iOS 27.2, with a copy of the Mac database): launch, list with source icons, HTML article on iPad, dark mode. The iPhone directly opened the remembered article at launch: fixed in `ContentView` (in compact width, only the article or summary tapped by the user is selected).

## Workflow follow-up

- Install on a real iPhone/iPad from Xcode and test Ollama via the Mac's IP on the local network ("local network" permission).
- Archive the change once validated (`/opsx:archive`).
