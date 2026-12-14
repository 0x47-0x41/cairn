# Design

## Context

`HTMLView.page(_ body:scale:)` (`App/HTMLView.swift`) wraps the feed HTML in a document whose inline `<style>` fixes `font: -apple-system-body`, `font-size: 15 * scale px`, `line-height: 1.55` and `max-width: 42em`. The view reloads the page whenever its `Load(html:scale:)` identity changes (another article, or a text size change), so a setting change re-renders without a manual refresh. Text size is stored under `TextScale.key` (`App/CairnApp.swift`: range 0.8...2.0, `stepped(_:by:)`), offered in the "Display" section of Settings (`SettingsView`, `App/DigestViews.swift`) as a value, a Stepper and an "Actual Size" reset button, and listed in `BackupSettings.settingKeys` (`App/Backups.swift`) so the daily backup carries it; the backup stores settings as typed key/value pairs (`.double`, `.string`, `.bool`, `.int`) and its format version does not change when keys are added. See proposal.md for the motivation and the spec delta for the requirements.

## Goals / Non-Goals

**Goals:**
- Serif or system sans-serif for the article content, and an adjustable column width, both persistent, resettable and backed up.
- The settings reach the page through CSS custom properties, as the idea asks.

**Non-Goals:**
- Font size (the existing "Article text size" requirement), line height, the article title and the source/date line, per-article overrides, View menu commands, digest typography.

## Decisions

- **Settings**: a `ReaderTypography` enum in `App/CairnApp.swift`, next to `TextScale`, with `fontKey = "articleFontFamily"` (String; `system` and `serif`, `CaseIterable`) and `columnWidthKey = "articleColumnWidth"` (Double; range 30...60, step 2, default 42 = today), plus a `stepped` helper like `TextScale`'s. An unknown font value reads as `system`, like `CairnColor` reading an unknown color as none. The column stays in `em`, so the measure scales with the text size and stays consistent when zooming; a pixel range was rejected because it would fight the zoom.
- **CSS variables**: in `page(_:scale:)`, `:root` defines `--cairn-font` and `--cairn-column`, and `body` reads them (`font-family: var(--cairn-font)`, `max-width: var(--cairn-column)`). `system` maps to `-apple-system, BlinkMacSystemFont`, `serif` to `ui-serif, Georgia, serif` (New York is the macOS system serif; Georgia covers the rest). The `font: -apple-system-body` shorthand is replaced by the explicit family list: the size and line-height were already set separately, so the `system` rendering is unchanged.
- **Application**: both settings join `HTMLView`'s `@AppStorage` values and the `Load` identity, so a change reloads the page exactly like a text size change (the scroll position resets). Rejected alternative: updating the two variables in place with `callJavaScript`, which would keep the scroll but add a live-update path the view does not have today, for a change the user makes rarely.
- **Settings UI**: in the "Display" section, under "Text size": a `Picker` "Font" (System / Serif) and a `LabeledContent` "Column width" with the value, a Stepper whose ends disable at the bounds, and a reset button — mirroring "Text size" row for row. The labels go through `Localizable.xcstrings` (fr and en), like every other user-facing string.
- **Backup**: both keys join `BackupSettings.settingKeys` (font as `.string`, width as `.double`). No backup spec change: "Backup contents" already covers "the app settings" generically. No format version bump, as for `notifiesNewArticles` and the cairn colors.

## Risks / Trade-offs

- [The page reloads on a typography change, resetting the scroll] → same behavior as the text size today; the setting is changed rarely, accepted.
- [A backup written by this version restored by an older version] → the unknown keys are ignored on restore, the reading pane keeps its defaults.
- [`ui-serif` missing a glyph on some systems] → the `Georgia, serif` fallback chain covers it; both are system faces, no download.
