# Tasks

## 1. Project and configuration

- [x] 1.1 Remove the `Cairn iOS` target from `project.yml` (and the comment about shared schemes that is now pointless), then check that `xcodegen` succeeds and that `xcodebuild -list` only lists the `Cairn` scheme
- [x] 1.2 Delete `iOS/Info.plist` and `Config/Signing.xcconfig`, remove `Config/Local.xcconfig` from `.gitignore`, and check that `grep -rn "Signing.xcconfig\|iOS/Info.plist" project.yml` returns nothing

## 2. App code

- [x] 2.1 Delete `App/BackgroundRefresh.swift`, `AppState.runInBackground` and the `.backgroundTask`/`scenePhase` from `CairnApp.swift`; remove `inBackground` from `makeDigest` if no Mac caller passes it as `true` anymore
- [x] 2.2 In `AppState`, `CairnApp`, `DigestNotifications`, `DigestViews`, `HTMLView`, `SidebarView`, `SourceIcon`: keep the macOS branch without a directive and delete the iOS branches (UIKit imports included)
- [x] 2.3 In `ContentView` and `ArticleDetailView`: delete stacked navigation, `horizontalSizeClass`, pull to refresh, iPad/UIKit sharing wrappers; keep the macOS branch without a directive
- [x] 2.4 Check that `grep -rnE "os\((iOS|macOS)\)|UIKit|UIApplication|horizontalSizeClass|BGTask|iPhone|iPad" App` returns nothing and that `xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build` succeeds without new warnings
- [x] 2.5 Check that `cd CairnCore && swift test` still passes

## 3. Documentation and specs

- [x] 3.1 Remove from `README.md` the iOS prerequisite, the simulator build command, the "iPhone and iPad" section and the "on iOS" mention in the Subscriptions section; describe `App/` as the Mac app; check that `grep -nE "iOS|iPhone|iPad" README.md` returns nothing

## 4. Mac app verification

- [x] 4.1 Launch `build/Build/Products/Debug/Cairn.app` and check: adding a subscription (by a site's address), reading, selection mode and its actions under the list, sharing, full article, article summary, daily digest "now", Settings (Display included), closing the window without quitting the app

## Workflow follow-up

- Tell the user that `Config/Local.xcconfig` (unversioned, team identifier) can be deleted from their disk.
- Archive the change (`/opsx:archive`), then delete the `openspec/specs/ios-app` folder left without requirements.
