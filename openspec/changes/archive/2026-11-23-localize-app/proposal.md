# Proposal

## Why

Cairn exists only in French: `developmentLanguage` is `fr` and all texts are hard-coded in French, in the app as well as in the CairnCore errors. A user whose system is not in French cannot use the app in their language. We want to follow the macOS language: French if the system is in French, English otherwise.

## What Changes

- The interface (menus, buttons, help texts, alerts, settings, notifications, error messages) is shown in French when the system's preferred language is French, and in English for any other language.
- The source language of the code goes from French to English: the code's texts are rewritten in English, `developmentLanguage` becomes `en`, and a String Catalog (`Localizable.xcstrings`) carries the French translations. Same in CairnCore (`defaultLocalization: "en"`, catalog in `Bundle.module`).
- Article summaries and the daily digest are written in the app's language (instead of always in French).
- The Markdown export of a cairn follows the app's language.
- Data already saved (cairn names, folders, tags, summaries already produced) stays as is.

## Capabilities

### New Capabilities
- `app-language`: choice of the interface language according to the system language (French or English, English by default).

### Modified Capabilities
- `article-summary`: the summary is written in the app's language, no longer always in French.
- `daily-digest`: the digest is written in the app's language, no longer always in French.

## Impact

- `project.yml` (`developmentLanguage: en`) and the regenerated Xcode project (`knownRegions` en and fr).
- All `App/` files that contain visible texts (~110 texts), including `DigestNotifications.swift`.
- CairnCore: `Package.swift` (`defaultLocalization`), `CairnError`, `Summarizer` (unavailability messages), `SearchToken`, `CairnExport`, prompts of `Library.digestPrompt` and `Library.articleSummaryPrompt`.
- CairnCore tests that compare French texts (`CairnExportTests`, `SearchTokenTests`, etc.).
- No new dependency.
