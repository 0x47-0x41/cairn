# Tasks

## 1. Inspector

- [x] 1.1 Remove the bottom pane from `ArticleDetailView` and add `.inspector` bound to `@AppStorage("inspectorShown")` (true by default), with a bounded column width
- [x] 1.2 Rewrite `KeptEditor` as a grouped `Form`: Cairn section (cairn choice or name, "Kept on"), "Notes" section, "Tags" section; for an unkept article, `ContentUnavailableView` with `KeepButton`
- [x] 1.3 Tag capsules in neutral system colors, `xmark.circle.fill` remove button, add field in `.roundedBorder`, suggestions kept

## 2. Commands

- [x] 2.1 Add the Inspector button last in `ReaderToolbar`, disabled except for a single displayed article, and in `ReaderToolbar.empty`
- [x] 2.2 Add to the View menu a "Show / Hide inspector" command (⌃⌘I) on the same key as the button (`InspectorCommands()` rejected: half-translated label)

## 3. Verification

- [x] 3.1 Screenshots in Cairn Dev: kept article with notes and tags, unkept article, closed inspector, multi-selection, in light and dark; verify that the state is kept after relaunch and that changing cairn from the inspector keeps notes and tags
- [x] 3.2 Build the app (`xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build`) and verify `BUILD SUCCEEDED`
