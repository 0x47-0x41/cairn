# Tasks

## 1. Configuration

- [x] 1.1 Set `developmentLanguage` to `en` in `project.yml`, regenerate with `xcodegen` and verify that `project.pbxproj` has `developmentRegion = en` and `knownRegions` with `en` and `fr`
- [x] 1.2 Add `defaultLocalization: "en"` and the (empty) `Localizable.xcstrings` resource to `CairnCore/Package.swift`, and verify that `swift build` in `CairnCore` passes

## 2. CairnCore

- [x] 2.1 Rewrite in English with `String(localized:bundle: .module)` the texts of `CairnError`, `Summarizer` (unavailability, Claude errors), `SearchToken`, `CairnExport`, add the fr translations (current text) to the catalog, adapt `CairnExportTests` and `SearchTokenTests` to English and verify that `swift test` passes
- [x] 2.2 Switch `Library.digestPrompt` and `articleSummaryPrompt` to English with a `language` parameter (default: `Bundle.module.preferredLocalizations.first`) that adds "Write the summary in French/English.", add a test per language and verify that `swift test` passes

## 3. App

- [x] 3.1 Rewrite in English the SwiftUI literals of `ArticleDetailView`, `ContentView`, `SidebarView`, `DigestViews`, `CairnApp` (menus, settings, alerts, help texts) and verify that the Xcode build extracts them into `App/Localizable.xcstrings`
- [x] 3.2 Switch to `String(localized:)` the texts built as `String` (`AppState.message`, `DigestNotifications`, ternaries, `Backups`, `Updates`, export file names), found by grep (`? "`, `= "`, `.title =`), and verify that no French text remains in `App/*.swift` (`grep -n '"[^"]*[éèàêçù][^"]*"' App/*.swift` empty, apart from data)
- [x] 3.3 Replace the plural ternaries (selected articles, delete N articles, remove from cairn, new articles) with an interpolated key with fr/en plural variations in the catalog, and verify "1 article sélectionné" / "3 articles sélectionnés" in Cairn Dev
- [x] 3.4 Fill in all the fr translations in `App/Localizable.xcstrings` (taken from the current text) and verify that the catalog has no key in the "new" or "needs review" state

## 4. Verification

- [x] 4.1 Run `/cairn-check` (CairnCore tests and Xcode build) and verify that it passes
- [x] 4.2 Launch Cairn Dev with `-AppleLanguages "(en)"` then `"(fr)"` and `"(de)"` (`/cairn-run`), go through the sidebar, list, article, inspector, settings and menus, and verify: English, French, English
- [x] 4.3 Update the README if it describes the app as French only, and verify the rendering

## Workflow follow-up

- `/opsx:archive`, `feat:` commit, then tick the idea in issue #20 (`/cairn-idea done`).
