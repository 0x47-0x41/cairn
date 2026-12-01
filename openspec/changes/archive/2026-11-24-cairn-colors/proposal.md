# Proposal

## Why

With several cairns ("Work", "Reading", "Recipes"…), they all carry the same symbol in the sidebar and the same "kept" mark in the article list: you cannot tell which cairn an article is in without opening it. A color per cairn, like Finder tags, makes this sorting visible at a glance.

## What Changes

- Each cairn can be given a color from a fixed palette: red, orange, yellow, green, blue, purple, gray. By default, it has none and keeps the accent color, as today.
- The color is chosen from the context menu of the cairn in the sidebar ("Color" submenu, with "No color").
- The cairn symbol in the sidebar and the "kept" mark of an article row take the color of the article's cairn. On a selected row, the mark stays white.
- The color is synced with iCloud like the rest of the cairn, and included in the backup; an older backup restores with colorless cairns.

## Capabilities

### New Capabilities

### Modified Capabilities
- `cairn`: addition of a "Cairn color" requirement.
- `backup`: "Backup contents" includes the color of cairns.

## Impact

- `CairnCore/Sources/CairnCore/Models.swift`: optional attribute on `Cairn` (CloudKit-compatible, no migration). An enumeration of the palette colors in CairnCore.
- `CairnCore/Sources/CairnCore/Backup.swift`: optional colors field, without changing the format version.
- `App/SidebarView.swift` (context menu, symbol), `App/ContentView.swift` (`KeptMark`), `App/Localizable.xcstrings` (color names).
- CairnCore backup tests.
- Out of scope: emoji, free color (color picker), tag color, color in the Markdown export and in Spotlight.
