# Tasks

## 1. Settings and page (App)

- [x] 1.1 Add the `ReaderTypography` enum in `App/CairnApp.swift` next to `TextScale`: font key (`articleFontFamily`, values `system` and `serif`), column width key (`articleColumnWidth`, range 30...60, step 2, default 42) and a `stepped` helper like `TextScale`'s; check that the build passes
- [x] 1.2 In `App/HTMLView.swift`, read both settings, define `--cairn-font` and `--cairn-column` in `page(_:scale:)` and use them in `body`, and add both to the `Load` identity so a change reloads the page; check that the build passes
- [x] 1.3 Add the "Font" picker and the "Column width" stepper with its reset to the "Display" section of Settings (`App/DigestViews.swift`), mirroring the "Text size" row, with the labels in `App/Localizable.xcstrings` (fr and en); check that the build passes
- [x] 1.4 Add both keys to `BackupSettings.settingKeys` (`App/Backups.swift`); check that the build passes

## 2. Verification

- [x] 2.1 Check in Cairn Dev with `cairn-run`: Serif changes the content font but not the title and the source line, the column width steps between 30 and 60 and resets to 42, both choices survive a restart, and a backup written after a change restores them

## Workflow follow-up

- `/opsx:archive`, `feat:` commit, then tick the idea in issue #20 with `/cairn-idea`.
