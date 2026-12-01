# Tasks

## 1. Quote

- [x] 1.1 `Library.appendQuote(_:to:)` in CairnCore: trimming, `> ` per line, blank line before a non-empty note, empty passage has no effect; tests in `CairnCoreTests` (`swift test` green)

## 2. Reader

- [x] 2.1 `HTMLView`: read the selection by script in `.defaultClient`, published as a `FocusedValue`; verify that a `print` of the selection is correct in Cairn Dev
- [x] 2.2 `ArticleDetailView`: "Highlight" action on the displayed article — keep first (one cairn: directly; several: "Highlight in" + cairns; ⇧⌘H has no effect if not kept), then `appendQuote` on the note; the inspector's note updates
- [x] 2.3 Text context menu: "Highlight" / "Highlight in"; if the `WebView` API does not allow it, note it in design.md and stick to the Edit menu

## 3. Menu and shortcut

- [x] 3.1 "Highlight" in the Edit menu (`CairnApp.swift`, after "Search"), ⇧⌘H; without a selection, no change to the note

## 4. Verification

- [x] 4.1 In Cairn Dev: scenarios of the spec (kept article, two paragraphs, unkept with one and two cairns, no selection, no highlight on reopening); `swift test` green and `BUILD SUCCEEDED`
