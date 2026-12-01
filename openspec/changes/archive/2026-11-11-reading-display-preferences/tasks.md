# Tasks

## 1. Text size

- [x] 1.1 In `App/CairnApp.swift`, View menu, add "Increase Text Size" (⌘+), "Decrease Text Size" (⌘−) and "Actual Size" (⌘0) on `@AppStorage("articleTextScale")`: 10% steps between 0.8 and 2.0 rounded to the hundredth, commands disabled at the limits; verify that the `xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build` build succeeds
- [x] 1.2 Apply the scale in `App/HTMLView.swift` (base `font-size` `15 × scale` px, scale in the reload identifier) and in the header of `App/ArticleDetailView.swift` (title 17 pt × scale bold, source line 13 pt × scale); verify in the app with screenshots: ⌘+ enlarges title, source line, header icon and content together, ⌘0 returns to the current look, "Increase Text Size" is disabled at 2.0, and the size is kept when switching articles and after relaunch

## 2. List icons

- [x] 2.1 Add to the View menu the "Icons in the Article List" checkbox on `@AppStorage("showListIcons")` (default true) and only show `SourceIcon` in `ArticleListView` rows if it is checked; verify in the app with screenshots: unchecked, rows no longer have an icon but keep the unread dot, the sidebar and the header keep their icons, and the choice is kept after relaunch
