# Tasks

## 1. Model and backup (CairnCore)

- [x] 1.1 Add `CairnColor` and `Cairn.color` (optional, nil by default) with `Cairn.cairnColor`; check with a test that an unknown value is nil (`swift test --only-use-versions-from-resolved-file`)
- [x] 1.2 Add an optional `cairnColors` to `Backup`, write it and restore it; check with tests: a blue cairn comes back blue, a backup without the field restores with colorless cairns

## 2. Interface

- [x] 2.1 Tint the cairn symbol in `SidebarView` and add the "Color" submenu to the context menu of a cairn, with the labels in `Localizable.xcstrings` (fr and en); check that the build passes
- [x] 2.2 Pass the color of the article's cairn to `KeptMark` in `ContentView`, white on a selected row; check that the build passes

## 3. Verification

- [ ] 3.1 Check in Cairn Dev with `cairn-run`: coloring a cairn blue changes its symbol and the mark of its articles, two cairns of different colors in "All articles", "No color" restores the accent color, white mark on the selected row, an article moved from one cairn to another changes color

## Workflow follow-up

- `/opsx:archive`, `feat:` commit, then tick the idea in issue #20 with `/cairn-idea`.
