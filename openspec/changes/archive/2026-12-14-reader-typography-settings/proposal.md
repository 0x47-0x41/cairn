# Proposal

## Why

The reading pane renders every article with the same system sans-serif font and the same 42em column: a reader who prefers a serif face, or a narrower or wider measure, has no way to adjust it, and the existing text size control only changes the size. Typography settings make long-form reading comfortable.

## What Changes

- The article content can be displayed in a serif face or in the system sans-serif, chosen from the "Display" section of Settings.
- The width of the text column can be adjusted within a bounded range, with a reset to the current default (42em).
- Both choices are kept from one launch to the next and included in the daily backup, like the text size.
- The settings reach the page through CSS custom properties defined in `HTMLView.page`, as the idea asks.

## Capabilities

### New Capabilities

### Modified Capabilities
- `article-reading`: addition of an "Article typography" requirement (font family and column width of the article content).

## Impact

- `App/HTMLView.swift`: CSS variables in `page(_:scale:)`, and the two settings added to the load identity so a change reloads the page.
- `App/CairnApp.swift`: a `ReaderTypography` enum next to `TextScale` (keys, font values, column width range).
- `App/DigestViews.swift`: the "Font" picker and "Column width" stepper in the "Display" section of Settings.
- `App/Backups.swift`: the two keys added to `BackupSettings.settingKeys` (the backup format is unchanged).
- `App/Localizable.xcstrings`: new labels (fr and en).
- Out of scope: font size (already "Article text size"), the article title and header font, line height, per-article overrides, View menu commands, digest typography.
