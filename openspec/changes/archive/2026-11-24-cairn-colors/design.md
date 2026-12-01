# Design

## Context

`Cairn` (`CairnCore/Models.swift`) is a SwiftData model synced through CloudKit: every property has a default value or is optional. The sidebar (`SidebarView`) displays each cairn with `Label(cairn.name, image: "cairn")` and a context menu (Rename…, Delete cairn…). The article row displays `KeptMark`, the `cairn.fill` symbol in the accent color, white on a selected row (`backgroundProminence`). The backup (`Backup`, version 1) lists cairns by name (`cairns: [String]`) and has already added an optional field without changing version (`notifiesNewArticles`). See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- One color per cairn, synced, backed up, visible in the sidebar and on rows.
- No data migration, no new backup format version.

**Non-Goals:**
- Emoji, free color, tag color, color in the Markdown export and Spotlight.

## Decisions

- **Storage**: `public var color: String?` on `Cairn`, nil by default (no color). A `CairnColor: String, CaseIterable` enumeration in CairnCore (`red`, `orange`, `yellow`, `green`, `blue`, `purple`, `gray`) provides the palette; `Cairn.cairnColor` reads `color` via `CairnColor(rawValue:)`, so an unknown value (written by a future version) means "none". Rejected alternative: storing RGB components, which do not adapt to dark mode and open the door to a free color, out of scope.
- **Rendering**: in the app, a `CairnColor.color` extension to the SwiftUI system colors (`.red`, `.orange`…), which adapt to dark mode and increased contrast; without a color, `.tint` as today.
- **Sidebar**: `Label { Text(cairn.name) } icon: { Image("cairn").foregroundStyle(...) }` to tint only the symbol.
- **Selected symbol**: like the "kept" mark, the cairn symbol turns white when the sidebar row is selected (`backgroundProminence`), otherwise a blue cairn disappears on the blue highlight.
- **Menu swatches**: macOS menus draw SF symbols in a single color; each swatch is therefore a non-template image (`NSImage`, `isTemplate = false`) that keeps its color.
- **"Kept" mark**: `KeptMark` receives the color of the article's cairn (`article.cairn?.cairnColor`); on a selected row, white keeps priority.
- **Menu**: "Color" submenu in the context menu of a single cairn, an inline `Picker` ("No color" then the seven colors, each with a swatch), between "Rename…" and "Delete cairn…".
- **Backup**: optional field `cairnColors: [String: String]?` (cairn name → color), written only for colored cairns; absent from older backups, it decodes to nil. The restore applies the color to the cairn of that name. The format version stays 1, as for `notifiesNewArticles`.

## Risks / Trade-offs

- [Yellow is hard to read on a light background] → system color, which already darkens it a bit; same palette as the Finder, accepted.
- [A backup written by this version restored by an older version] → the unknown field is ignored on decoding, cairns come back without a color.
- [Two Macs, one not yet updated] → the CloudKit attribute is ignored by the old version, which does not erase it.
